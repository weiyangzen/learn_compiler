# Research: sources/bpf-next/include/hyperv/hvhdk_mini.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/hyperv/hvhdk_mini.h`
Compact Hyper-V host/root ABI building blocks. It defines generic-set formats, scheduler/system/property enums, partition property codes/capability structs, GPA mapping/access structures, sleep/crashdump/system-property payloads, port/device/interrupt structures, and PCI/device identity encodings used by root-partition hypercalls. Study note: this file is more management/control-plane oriented than `hvgdk_mini.h`, but it is equally ABI-sensitive because many unions encode TLFS wire formats.
