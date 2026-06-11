# Research: sources/bpf-next/arch/parisc/mm/fault.c

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/mm/fault.c`
- Purpose: handles parisc page faults, exception-table fixups, fault classification by instruction type, signal delivery, and a special non-access DTLB fault path for probe/cache instructions.
- Key symbols/deps: major functions are `parisc_acctyp`, `fixup_exception`, `trap_name`, `do_page_fault`, and `handle_nadtlb_fault`; depends on Linux MM, extable, perf, and trap infrastructure plus parisc register layout in `struct pt_regs`.
- Integration/risks/study notes: this is the architecture page-fault core, bridging raw trap codes and Linux `handle_mm_fault()`/signal behavior; notable details are instruction decoding to infer `VM_READ`/`VM_WRITE`/`VM_EXEC`, encoded extable fixups that also stuff `-EFAULT` into a GPR, and careful user-vs-kernel fault separation; the goto-heavy flow and mixed lock ownership around retry/error paths are the main study points.
