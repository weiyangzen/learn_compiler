# Research: sources/bpf-next/include/asm-generic/kvm_para.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/kvm_para.h`
- Purpose: generic stubs for paravirtual KVM feature queries.
- Key symbols: `kvm_check_and_clear_guest_paused`, `kvm_arch_para_features`, `kvm_arch_para_hints`, `kvm_para_available`, all returning false/0.
- Dependencies/integration: includes UAPI KVM paravirt definitions; callers can compile without arch support.
- Risks/study notes: pure fallback; any caller needing actual KVM hints must expect zeroed behavior here.
