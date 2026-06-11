# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-boot-vector.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-boot-vector.h`
Purpose: ABI for Octeon boot-vector/NMI redirection table.

Important symbols/configuration:
- `OCTEON_BOOT_MOVEABLE_MAGIC1` identifies movable boot-bus code.
- `struct cvmx_boot_vector_element` contains `target_ptr` plus three opaque app arguments.
- `cvmx_boot_vector_get()` returns the vector table base.

Dependencies:
- Includes `asm/octeon/octeon.h`.

Integration role:
- Lets software install per-CPU NMI targets; comments document which registers are clobbered by the vectoring code and what state is preserved.

Risks:
- This is an ABI contract with assembly/boot code; structure layout and NMI semantics are fixed.
- `target_ptr` must be a kseg0/xkphys address per the comment.

Study notes:
- The comments are more important than the code here; they define preservation/clobber rules for NMI dispatch.
