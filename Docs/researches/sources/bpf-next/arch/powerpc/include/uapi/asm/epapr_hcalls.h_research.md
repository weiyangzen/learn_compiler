# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/epapr_hcalls.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/epapr_hcalls.h`
Purpose: defines ePAPR hypercall tokens, vendor IDs, byte-channel limits, and return codes. Dependencies/integration: guest/hypervisor ABI used by paravirtualized environments and KVM extensions; risk/study note: `_EV_HCALL_TOKEN()` composition is the key convention.
