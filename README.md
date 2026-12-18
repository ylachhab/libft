# Libft

A small C library implementing string, memory, character and allocation
helpers for the 42 Network. The bonus target adds linked-list utilities.

```sh
make
make bonus
```

Include [`libft.h`](libft.h) in a C caller and link `libft.a`. For example,
with a local caller that includes `libft.h`:

```sh
cc -I. example.c libft.a -o example
```

The library separates public declarations from the individual
implementations so it can be reused by projects such as Minishell.
