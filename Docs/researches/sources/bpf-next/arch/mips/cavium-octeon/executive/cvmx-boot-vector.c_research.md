# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-boot-vector.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-boot-vector.c`
- Purpose: programs the Octeon boot/reset vector and allocates a per-core reset-target table.
- Important symbols: `_cvmx_bootvector_data[16]` embeds the reset handler instruction stream and metadata; `cvmx_boot_vector_init()` writes the vector words into boot-location CSRs, patching out KScratch use on older chips and installing the vector-table pointer; `cvmx_boot_vector_get()` allocates/returns the named boot-vector table via bootmem.
- Dependencies/integration: depends on `cvmx_bootmem_alloc_named_range_once()`, physical-address conversion, boot-location CSRs, and exported `struct cvmx_boot_vector_element`.
- Risks/study notes: instruction words are ABI/hardware-critical binary data; comments include a disassembly that is the best guide for auditing behavior.
