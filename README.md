# ttyecho

echo commands to other terminal

```bash
wget https://raw.githubusercontent.com/benvan/.dotfiles/master/scripts/c/ttyecho.c
gcc -O3 -o ttyecho ttyecho.c
mv ttyecho /usr/bin/
ttyecho -n /dev/pts/1 ls
```
