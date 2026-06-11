# Research: sources/bpf-next/arch/s390/include/asm/kvm_host_types.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/kvm_host_types.h`
Defines the exact low-level KVM/SIE binary layouts: BSCA/ESCA entries, IPTE control, utility bits, machine-check volatile info, the massive packed/aligned `struct kvm_s390_sie_block`, ITDB, and full `struct sie_page`. This is ABI-critical memory shared with the hardware SIE instruction, with many offset comments and bit definitions (`ICPT_*`, `ECA_*`, `ECB*`, `CPUSTAT_*`, CR masks). Integration is direct with `kvm_host.h`, lowcore/machine check handling, PV handles, and hardware interception flow; the major risk is any field-order, size, or alignment drift, because this header is effectively hardware protocol rather than normal C structure design.
