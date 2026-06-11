# Research: sources/bpf-next/include/linux/bitops.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/bitops.h`
Purpose: common bit-operations façade that normalizes architecture-specific and generic bitops, plus helper math around bit counts, rotates, parity, and sign extension.

Important symbols/configuration: sizing macros (`BITS_TO_LONGS/U64/U32/BYTES`, `BYTES_TO_BITS`), `bitop()` wrapper that selects generic C implementations when arguments are compile-time constants, exported non-atomic wrappers (`__set_bit`, `__clear_bit`, `test_bit`, etc.), compile-time prototype checks (`__check_bitop_pr`), population count dispatch via `hweight_long()`, rotate helpers (`rol*`/`ror*`), `sign_extend32/64()`, `fns()`, pointer-bit helpers (`__ptr_*`), and kernel-only atomic-mask helpers (`set_mask_bits`, `bit_clear_unless`).

Dependencies: pulls in `linux/bits.h`, `linux/typecheck.h`, generic non-atomic asm-generic bitops, then architecture overrides from `asm/bitops.h`.

Integration role: central compatibility layer for all kernel code manipulating bitfields/bitmaps; the `bitop()` macro is specifically designed to preserve constant-foldability despite arch inline asm implementations.

Risks: the API mixes atomic and non-atomic naming conventions; the underscored versions here are explicitly non-atomic wrappers, so misuse in concurrent contexts is a correctness risk. `bitop()` relies on compile-time knowledge of both bit index and pointed value; subtle optimizer differences can affect whether constant folding happens.

Study notes: this file is mostly about performance portability. The static assertions are important: they force arch, generic, and const-optimized signatures to stay compatible.
