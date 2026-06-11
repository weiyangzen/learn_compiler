# Research: sources/bpf-next/arch/mips/cavium-octeon/octeon-memcpy.S

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/octeon-memcpy.S`
- Purpose: optimized Octeon/MIPS64 assembly for `memcpy`, `memmove`, `__raw_copy_from_user`, `__raw_copy_to_user`, and reverse copy helper `__rmemcpy`.
- Important symbols: exported `memcpy`, `memmove`, `__raw_copy_from_user`, `__raw_copy_to_user`; exception-table macro `EXC`; load/store exception labels `l_exc*` and `s_exc_p*u`.
- Dependencies/config: MIPS64 register/ABI headers, kernel exception table support, endianness-selected unaligned load/store sequences, and user-copy conventions from `uaccess`.
- Integration role: shared backend for normal kernel memory copies and fault-tolerant user copies on Octeon.
- Risks: extremely exception-path sensitive; comments define invariants around `AT`, `src`, and `dst` that must remain true for fault recovery; assembly assumes Octeon tolerates unaligned destination stores efficiently.
- Study notes: forward fast paths use large 16-word bursts plus prefetch; unaligned-source handling reconstructs aligned words with `ldl/ldr` or endian-swapped equivalents; `memmove` falls back to reverse byte copy when overlap requires it.
