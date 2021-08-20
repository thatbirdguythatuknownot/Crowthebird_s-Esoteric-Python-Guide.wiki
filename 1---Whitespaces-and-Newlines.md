This chapter is using the same representations of spaces and tabs in IFcoltransG's esoteric python guide (`·` for space and `↹` for tab).<br/>
# Indentation and Operators
<br/>

In PEP8, 4 spaces is the recommended indentation; no tabs are used as indentation; and spaces are put around operators (except for `.` and the unary operators). But anyways, to make esoteric code, we can choose not to do that.<br/>
```py
if ↹ 1:
↹ ↹ · ↹ ↹ · 'Hey, this works!'
· ↹ · ↹ ↹ · "But this doesn't work, because we replaced the first tab with a space"
↹ ↹ ↹ · ↹ · "This also doesn't work, because the order of spaces and tabs are switched"
```
```py
while · 2:
· · · 'We can use three spaces'
· · · [
· · · · · ↹ · · · 'But in these hanging indents',
· 'We can use any indentation we want!',
· · · ↹ ↹ 'This works',
↹ · ↹ · ↹ · · 'This also does',
↹ · ↹ · ↹]
· · · if'a': # We can use absolutely no spaces at all between a keyword and a string
↹ · ↹ · ↹ · "This doesn't work, because the first three characters for indentation is a tab, a space, and a tab instead of three spaces"
· · · ↹ · ↹ · ↹ · 'But this works, because the first three characters for indentation are three spaces'
```
```py
2. # There's a difference between this
2 · . # And this (this causes a `SyntaxError`); the explanation is if there's some one-line whitespace[s] between an object and a dot, the dot is interpreted as an attribute access operator instead
print(2 ↹ · ↹ . ↹ ↹ ↹ ↹ ↹ ↹ ↹ ↹ ↹ ↹ __class__)
<class 'int'>
print(2..__class__)
<class 'float'>
```
<br/>

# Semicolons
<br/>
Newlines can be replaced by semicolons (`;`), as in this code example:

```py
print('a');print('b');True
```
But beware, scoping keywords (atleast that's what I call them, e.g. `while`, `if`, `elif`, `else`, `for`, `def`, and `class`) cannot come after a semicolon:
```py
print('Not valid');while True:
```
```py
  File "<stdin>", line 1
    print('Not valid');while True:
                       ^^^^^
SyntaxError: invalid syntax
```
While some, like `import` and `from`, are allowed:
```py
>>> print('A');import math;from random import randint
A
>>> math
<module 'math' (built-in)>
>>> randint
<bound method Random.randint of <random.Random object at [hex address]>>
```
If you only have one line within a block, you can use semicolons instead of newlines and indents.
```py
>>> n = 5
>>> if n%4:print('Not a',end=' ');print('leap year')
Not a leap year
>>> 