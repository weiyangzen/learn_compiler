# Research: sources/bpf-next/include/linux/crash_dump.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/crash_dump.h`
Public vmcore/kdump access API: elfcorehdr allocation/reads, oldmem copying/remapping, vmcore usability checks, vmcore callback registration, device dump hooks, and helper range list management. It sits between architecture dump setup, `/proc/vmcore`, and drivers that manage special RAM; the risky bits are sentinel-address semantics (`ELFCORE_ADDR_MAX/ERR`), callback-based RAM filtering, and config-specific API disappearance.
