# ssh-resume

Interactive terminal resume over SSH.

```bash
ssh victorpatrin.dev
```

## Local Development

```bash
go run .                        # Start SSH server on :2222
ssh -p 2222 localhost           # Connect in another terminal
```

## Docker

```bash
make up                         # Build and run container
ssh localhost                   # Connect (port 22 mapped to 2222)
make down                       # Stop
make logs                       # Tail logs
```

## Stack

- [Wish](https://github.com/charmbracelet/wish) — SSH server
- [Bubbletea](https://github.com/charmbracelet/bubbletea) — TUI framework
- [Lipgloss](https://github.com/charmbracelet/lipgloss) — Terminal styling
