# Research: sources/bpf-next/arch/powerpc/include/asm/fsl_hcalls.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/fsl_hcalls.h`
- Purpose: inline Freescale hypervisor call wrapper API over ePAPR hypercall entry.
- Important symbols: hypercall numbers `FH_*`, `FH_HCALL_TOKEN()`, inline wrappers such as `fh_send_nmi()`, `fh_partition_get_dtprop()`, `fh_partition_memcpy()`, `fh_dma_enable()`, `fh_get_core_state()`, and ABI structs like `struct fh_sg_list`.
- Dependencies/integration: depends on `asm/epapr_hcalls.h`, register-clobber macros `EV_HCALL_CLOBBERS*`, and `CONFIG_PHYS_64BIT` to split 64-bit physical addresses across registers.
- Risks/study notes: these wrappers encode calling convention directly in inline asm and are ABI-sensitive. `fh_partition_get_dtprop()` mutates `*propvalue_len` from `r4`, so caller buffer sizing logic is important.
