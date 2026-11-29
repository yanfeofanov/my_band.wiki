Код на python с каждой задачей "Шпиона" (задания 2.1-2.7)
```
#Воспомогательные функции
def cesar(text, k):
    lets='abcdefghijklmnopqrstuvwxyz'
    new_text=''
    for i in range(len(text)):
        if lets.index(text[i])+k>25 or lets.index(text[i])+k<0:
            new_k=(lets.index(text[i])+k)%26
        else:
            new_k=lets.index(text[i])+k
        new_text+=lets[new_k]
    return new_text


#Функции задач
def shifr():
    text=input('Цезарь: Введите текст (Шифруется только латиница): ')
    print('Зашифрованный текст: '+cesar(text, 1))

def count_vowels():
    text=input('Подсчёт гласных: Введите текст: ').lower()
    vowels=0
    vowels+=text.count('a')+text.count('e')+text.count('i')+text.count('o')+text.count('u')
    print('Кол-во гласных: '+str(vowels))

def reverse_sentence():
    text=input('Слова в обратном порядке: Введите текст: ')
    words=[]
    for word in text.split():
        words.append(word)
    new_text=''
    words.reverse()
    for word in words:
        new_text+=word+' '
    print('Слова в обратном порядке: '+new_text)
def check_anagram():
    words=[]
    for word in input('Проверка на анаграмму: Введите текст: ').split():
        words.append(word)
    anagram=False
    while True:
        if len(words[0])==len(words[1]):
            for i in words[0]:
                if words[0].count(i)==words[1].count(i):
                    words[0]=words[0].replace(i,'')
                    words[1]=words[1].replace(i,'')
                else:
                    print('Не анаграммы')
                    anagram=True
                    words[0]=''
                    break
                if words[0]==words[1]=='':
                    print('Анаграммы')
                    words[0]=' '
                    anagram=True
                    break
        else:
            if anagram==False:
                print('Не анаграммы')
            break

def most_using_char():
    text=input('Самая используемая буква/буквы: Введите текст: ')
    working_text=text
    most_using=[]
    best=0
    for i in text:
        if i in working_text:
            counter=text.count(i)
            if counter>best:
                most_using=[{'symbol':i,'num': counter}]
                best=counter
            elif counter==best:
                most_using.append({'symbol':i,'num': counter})
            working_text=working_text.replace(i, '')
    if len(most_using)==0:
        print('Кажется, текст ничего не содержит...')
    elif len(most_using)==1:
        print(f'Самый используемый символ: "{most_using[0]['symbol']}" ({most_using[0]['num']} раз)')
    else:
        print('Самые используемые буквы:')
        for i in range(len(most_using)):
            print(f'{i+1}. "{most_using[i]['symbol']}" ({most_using[i]['num']} раз)')

def shifr2():
    text=input('Шифр перестановки: Введите текст: ')
    new_text=''
    for i in range(len(text)):
        if i==len(text)-1 and (i+1)%2==1:
            new_text+=text[i]
        elif i%2==0:
            new_text+=text[i+1]
        else:
            new_text+=text[i-1]
    print(f'Зашифрованный текст: {new_text}')

def deshifr():
    text=input('Дешифровка: Введите зашифрованный текст (латиница): ').replace(' ','')
    best_k=100
    for k in range(26):
        new_text=cesar(text, -k)
        if new_text=='agent' and k<best_k:
            best_k=k
    if best_k==100:
        best_k=-1
        print('Подходящий сдвиг для слова agent (K): Нету (-1)')
    else:
        print(f'Подходящий сдвиг для слова agent (K): {best_k}')


# Главная функция
def spy(num):
    if num==1:
        shifr()
    elif num==2:
        count_vowels()
    elif num==3:
        reverse_sentence()
    elif num==4:
        check_anagram()
    elif num==5:
        most_using_char()
    elif num==6:
        shifr2()
    elif num==7:
        deshifr()
    elif num==8:
        print('1 - Шифр Цезаря\n2 - Кол-во гласных\n3 - Реверс слов\n4 - Анаграммы\n5 - Частотный словарь\n6 - Шифр перестановки\n7 - Дешифрорвка')
    else:
        print('Неверный ввод, повторите попытку')

# Меню с выбором функции
while True:
    try:
        ask=int(input('Цифра от 1 до 7 (8 - обозначения цифр): ').replace(' ',''))
    except Exception as e:
        print(f'Что-то не так. Вы либо ввели неверное число либо произошла ошибка при выполнении другой части программы. Ошибка: {e}')
    spy(ask)
```