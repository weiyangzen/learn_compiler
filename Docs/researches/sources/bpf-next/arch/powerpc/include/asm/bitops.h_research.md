# Research: sources/bpf-next/arch/powerpc/include/asm/bitops.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/bitops.h`
Purpose: Atomic and non-atomic bit operations plus bit-numbering helpers for PowerPC endianness conventions.

Important symbols/configuration: `PPC_BIT*` macros for IBM bit numbering, `DEFINE_BITOP`, `DEFINE_TESTOP`, `DEFINE_CLROP`, public APIs `arch_set_bit`, `arch_test_and_set_bit_lock`, `arch_xor_unlock_is_negative_byte`, `fls`, `fls64`, hweight declarations.

Dependencies: `asm-compat.h`, `synch.h`, `barrier.h`, and generic bitops headers.

Integration role: Architecture backend for Linux bitmaps, locks, scheduler bit operations, ext2 atomic setbit, and LE-oriented filesystem helpers.

Risks: Big-endian bit numbering differs from byte-oriented LE helpers; callers must use the right family. 32-bit optimization via `rlwinm` only applies for compile-time masks passing `is_rlwinm_mask_valid()`.

Study notes: The introductory comment is essential for understanding why bitmap numbering can look reversed on BE.
