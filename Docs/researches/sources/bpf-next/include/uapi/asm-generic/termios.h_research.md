# Research: sources/bpf-next/include/uapi/asm-generic/termios.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/termios.h`
Purpose: generic termios-adjacent UAPI for window sizing, legacy `termio`, and modem-line bits.

- Important symbols/config: `struct winsize`; `NCC=8`; `struct termio`; modem bits `TIOCM_*` and aliases `TIOCM_CD`, `TIOCM_RI`.
- Dependencies: `asm/termbits.h`, `asm/ioctls.h`.
- Integration role: complements `termbits.h` for ioctl payloads like `TIOCGWINSZ` and legacy tty interfaces.
- Risks: `termio` is smaller and legacy; mixing it with `termios` layouts is unsafe.
- Study notes: comments emphasize new architectures should prefer this generic header to avoid ABI drift.
