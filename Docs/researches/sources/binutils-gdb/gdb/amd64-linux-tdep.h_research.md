# Research: sources/binutils-gdb/gdb/amd64-linux-tdep.h

Source group: `group-000278-125ffdc19d02`
Grouped report: `Docs/researches/groups/group-000278-125ffdc19d02_research.md`

## `sources/binutils-gdb/gdb/amd64-linux-tdep.h`
Purpose: Linux AMD64/x32 declarations shared by Linux target code, mainly pseudo-register numbering and syscall enums for record/replay.

Important symbols/configuration:
- `AMD64_LINUX_ORIG_RAX_REGNUM` defines the Linux-only pseudo-register used for syscall restart state.
- `AMD64_LINUX_NUM_REGS` expands the register file to include `orig_rax`.
- `enum amd64_syscall` lists native amd64 syscall numbers.
- `enum amd64_x32_syscall` lists x32 syscall numbers, including the `0x40000000` discriminator bit and high-number x32-specific entries.

Dependencies/integration:
- Consumed by `amd64-linux-tdep.c` for syscall decoding, XML syscall support, and process record canonicalization.

Risks:
- The enums are partial ABI mirrors; omissions or stale values surface as replay gaps rather than compile-time failures.
- x32 numbering mixes base-bit-tagged values and high extended numbers, so misclassification is easy.

Study notes:
- This header is mostly ABI data, not logic.
- The `orig_rax` numbering contract must stay aligned with the Linux gregset mapping.
