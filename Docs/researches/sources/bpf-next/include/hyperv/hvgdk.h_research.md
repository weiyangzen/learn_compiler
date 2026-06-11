# Research: sources/bpf-next/include/hyperv/hvgdk.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/hyperv/hvgdk.h`
Higher-level Hyper-V guest development kit header. It includes `hvgdk_mini.h` and `hvgdk_ext.h`, defines Linux guest ID vendor info, very large packed ABI structs for enlightened VMCS/VMCB state, assist-page data, connection IDs, and GPA-unmap input, and exposes clean-field and synthetic-exit constants. Risks are high: packed layout and bitfields must match the Hyper-V TLFS exactly, and any field drift would break nested virtualization or hypercall ABI.
