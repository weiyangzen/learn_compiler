# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-bootmem.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-bootmem.h`
Purpose: boot-time physical memory allocator ABI and API for Octeon.

Important symbols/configuration:
- Defines allocator ABI constants: `CVMX_BOOTMEM_NAME_LEN`, `CVMX_BOOTMEM_NUM_NAMED_BLOCKS`, `CVMX_BOOTMEM_ALIGNMENT_SIZE`, and allocation flags.
- Core metadata structs: `cvmx_bootmem_block_header`, `cvmx_bootmem_named_block_desc`, `cvmx_bootmem_desc`.
- Exposes APIs for init, unnamed/named allocation, range-restricted allocation, once-init allocation, freeing named blocks, raw physical allocation/free, and lock/unlock.

Dependencies:
- Uses fixed-width integer types and assumes bootmem descriptor memory shared with bootloader.

Integration role:
- Boot and early-runtime code use this allocator to reserve physically contiguous memory before normal kernel allocators take over.

Risks:
- ABI comments are explicit: some structures are referenced from bootloader assembly, so layout changes are dangerous.
- `__cvmx_bootmem_phy_free()` warns that wrong size corrupts the free list.
- Alignment and address-range constraints are part of the public contract; misuse yields hard-to-debug early-boot failures.

Study notes:
- Distinguish “descriptor ABI” from “allocator API”.
- Named blocks are the main persistent coordination mechanism between boot stages/components.
