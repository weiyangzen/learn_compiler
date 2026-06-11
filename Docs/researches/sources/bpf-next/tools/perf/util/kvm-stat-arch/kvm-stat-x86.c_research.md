# Research: sources/bpf-next/tools/perf/util/kvm-stat-arch/kvm-stat-x86.c

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kvm-stat-arch/kvm-stat-x86.c`
x86 KVM stat backend. It provides exit decoding for VMX/SVM, plus separate timing groups for MMIO, IO port, and MSR access by defining begin/end pairing logic over `kvm_entry`, `kvm_exit`, `kvm_mmio`, `kvm_pio`, and `kvm_msr` tracepoints. It also adjusts default guest sampling on Intel hosts to use `cycles` instead of `cycles:P`, reflecting PEBS guest-switching issues described in comments. Dependencies include x86 uapi exit-reason tables, CPU vendor helpers, and parse-options. Risks: event pairing for MMIO is asymmetric by read/write type and easy to misread, and default-event argv injection again pushes memory/lifetime handling outward.
