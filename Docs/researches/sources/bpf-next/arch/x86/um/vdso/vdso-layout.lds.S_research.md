# Research: sources/bpf-next/arch/x86/um/vdso/vdso-layout.lds.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/vdso/vdso-layout.lds.S`
Purpose: shared linker layout for the UML vDSO shared object. Important sections: dynamic/linker metadata, note, eh_frame, rodata/data, altinstructions, aligned `.text`, explicit `PHDRS`. Dependencies: `VDSO_PRELINK` supplied by includer. Integration role: guarantees one RX PT_LOAD plus supporting headers in a predictable layout. Risks/study notes: section table and program headers are intentionally preserved/structured for tooling compatibility.
