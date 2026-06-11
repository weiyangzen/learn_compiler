# Research: sources/bpf-next/include/linux/sunrpc/xdrgen/nlm4.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/xdrgen/nlm4.h`
Purpose: generated XDR definitions for Network Lock Manager version 4. Important symbols/config: maxima (`LM_MAXSTRLEN`, `MAXNETOBJ_SZ`), lock/share/status structs, procedure numbers (`NLMPROC4_*`), `NLM4_PROG`, and many `NLM4_*_sz` macros including `NLM4_MAX_ARGS_SZ`. Dependencies/integration: used by lockd/NLM code speaking this protocol. Risks/study notes: procedure numbers and struct layouts are wire ABI; variable-length strings/netobjs require caller-side bounds discipline beyond the static size formulas.
