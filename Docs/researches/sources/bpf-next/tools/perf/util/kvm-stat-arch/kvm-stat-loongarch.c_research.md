# Research: sources/bpf-next/tools/perf/util/kvm-stat-arch/kvm-stat-loongarch.c

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kvm-stat-arch/kvm-stat-loongarch.c`
LoongArch KVM stat backend with slightly different event sequencing. It defines LoongArch exception codes, treats `kvm_exit` as the begin and either `kvm_enter` or `kvm_reenter` as the end, and adds child-event decoding for `kvm_exit_gspr` by inspecting the trapped instruction word to classify CPUCFG/CSR/IOCSR/IDLE cases. Dependencies include generic KVM stat helpers plus parse-events/PMU headers. Integration role is architecture-specific event pairing and key decoding. Risk lies in instruction-word classification logic and the unusual enter/reenter semantics, which differ from other backends.
