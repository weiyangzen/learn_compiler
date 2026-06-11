# Research: sources/bpf-next/arch/s390/lib/error-inject.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/error-inject.c`
- Purpose: architecture hook for function error injection.
- Important symbols: `override_function_with_return()` rewrites `regs->psw.addr` to the saved return address in `gprs[14]`, emulating `br 14`; marked `NOKPROBE_SYMBOL`.
- Dependencies: s390 `pt_regs`, kprobes, and generic error-injection infrastructure.
- Integration role: lets error injection force an immediate return from a probed function on s390.
- Risks: assumes entry register state matches normal calling convention; misuse outside the expected probe-on-entry context would corrupt control flow.
- Study notes: very small file, but ABI-relevant because it codifies how “skip function body” is represented on s390.
