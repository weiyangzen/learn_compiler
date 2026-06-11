# Research: sources/bpf-next/arch/arm64/kernel/crash_dump.c

Source group: `group-000731-73a26e393be9`
Grouped report: `Docs/researches/groups/group-000731-73a26e393be9_research.md`

## `sources/bpf-next/arch/arm64/kernel/crash_dump.c`
Purpose: minimal arm64 kdump helpers for reading old memory and the ELF core header from the crashed kernel.

Important symbols/configuration:
- `copy_oldmem_page()`: maps old physical memory with `memremap(..., MEMREMAP_WB)`, copies through `copy_to_iter()`, unmaps.
- `elfcorehdr_read()`: reads crash kernel ELF core header via `phys_to_virt()` and advances `*ppos`.

Dependencies:
- Generic crash dump interfaces (`linux/crash_dump.h`, `iov_iter`).
- Address conversion helpers from `asm/memory.h`.

Integration role:
- Backend used by kdump/kexec readers when exposing crashed-kernel memory and core metadata.

Risks:
- `copy_oldmem_page()` returns the copied byte count, not a strict success/failure code.
- `elfcorehdr_read()` assumes the header physical address is directly virtually accessible in the crash kernel.

Study notes:
- Very small file; the main arm64-specific choice is remapping pages rather than assuming direct mapping for arbitrary oldmem pages.
