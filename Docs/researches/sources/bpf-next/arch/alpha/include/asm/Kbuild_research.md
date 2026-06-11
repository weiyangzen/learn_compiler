# Research: sources/bpf-next/arch/alpha/include/asm/Kbuild

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/include/asm/Kbuild`
- Purpose: Alpha exported/generated asm-header build manifest.
- Important symbols/config: `generated-y += syscall_table.h`; `generic-y += agp.h asm-offsets.h kvm_para.h mcs_spinlock.h text-patching.h`.
- Dependencies: Kbuild header generation/symlink machinery.
- Integration role: tells header installation/generation which asm headers are Alpha-specific generated outputs versus generic asm-generic fallbacks.
- Risks: wrong generic/generated classification would break includes or installed UAPI/kernel header shape.
- Study notes: short but important for include-tree composition.
