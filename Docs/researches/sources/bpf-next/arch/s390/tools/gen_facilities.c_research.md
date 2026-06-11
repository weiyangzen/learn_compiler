# Research: sources/bpf-next/arch/s390/tools/gen_facilities.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/tools/gen_facilities.c`
Host utility that converts lists of facility bit numbers into generated `#define` arrays matching the s390 “bit 0 is MSB” numbering scheme. Key data is `facility_defs[]` for `FACILITIES_ALS`, `FACILITIES_KVM`, and `FACILITIES_KVM_CPUMODEL`, with build-time feature gating via `CONFIG_HAVE_MARCH_*`; dependencies are libc allocation/stdio only. Integration role is producing generated capability masks for the kernel/KVM; risks are bit-order correctness and config-dependent output drift. Study note: it packs bits into 64-bit words with inverted bit numbering per Principles of Operation.
