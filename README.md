# hello-clap-zig

A minimal CLAP gain plugin written in Zig using [clap-zig](https://github.com/szkkng/clap-zig).

Requires Zig 0.17.x.

Build & Install:

```bash
# Set -p to your CLAP plugin directory.
zig build --release=fast -p ~/Library/Audio/Plug-Ins/CLAP
```
