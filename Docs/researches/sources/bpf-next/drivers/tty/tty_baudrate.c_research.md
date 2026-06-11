# Research: sources/bpf-next/drivers/tty/tty_baudrate.c

Source group: `group-003391-4ba711d8a632`
Grouped report: `Docs/researches/groups/group-003391-4ba711d8a632_research.md`

## `sources/bpf-next/drivers/tty/tty_baudrate.c`
Purpose: library helpers for converting between termios baud encodings and concrete numeric input/output speeds, including arbitrary `BOTHER` rates and compatibility-preserving re-encoding.

Important symbols/configuration:
- Static lookup tables: `baud_table[]`, `baud_bits[]`, with sparc-specific alternate entries/order.
- Readers: `tty_termios_baud_rate()` and `tty_termios_input_baud_rate()` decode `c_cflag`/`IBSHIFT` plus `c_[io]speed`.
- Writers: `tty_termios_encode_baud_rate()` updates `c_cflag`, `c_ispeed`, `c_ospeed` to reflect actual applied rates, trying to map approximately to standard `Bxxxx` constants before falling back to `BOTHER`.
- Wrapper: `tty_encode_baud_rate()` mutates `tty->termios` directly.

Dependencies:
- Termios bit definitions (`CBAUD`, `CBAUDEX`, `BOTHER`, `IBSHIFT`) and TTY core types.

Integration role:
- Used by TTY drivers/core when reporting or normalizing speed settings, especially when hardware cannot deliver the exact requested rate.
- Exports symbols for broad in-kernel reuse.

Risks:
- Table ordering must stay synchronized with architecture termbits definitions; the file explicitly depends on that ABI contract.
- Re-encoding uses tolerance windows (`baud/50`) for legacy compatibility, so user-visible speeds may map back to neighboring standard constants rather than exact numeric values unless `BOTHER` was requested.

Study notes:
- The key distinction is decode vs encode: decode trusts existing bitfields; encode tries to preserve user intent while reflecting hardware reality.
- `B0` semantics are preserved: if output speed becomes zero, input is also forced to zero.
