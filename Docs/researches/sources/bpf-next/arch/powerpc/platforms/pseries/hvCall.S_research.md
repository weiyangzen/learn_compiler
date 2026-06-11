# Research: sources/bpf-next/arch/powerpc/platforms/pseries/hvCall.S

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/hvCall.S`
- Purpose: low-level PowerPC assembly stubs for pSeries hypervisor calls, including traced and raw variants, plus 9-argument forms.
- Important symbols/config: exported entry points include `plpar_hcall_norets[_notrace]`, `plpar_hcall`, `plpar_hcall_raw`, `plpar_hcall9`, and `plpar_hcall9_raw`. Under `CONFIG_TRACEPOINTS`, `HCALL_INST_PRECALL`/`POSTCALL` save arguments and invoke `__trace_hcall_entry/exit`; `CONFIG_JUMP_LABEL` controls fast static-branching for trace enablement.
- Dependencies/integration: uses `HVSC` instruction, PACA field `PACASRR_VALID`, stack ABI slots `STK_PARAM()`, and optional tracepoint refcount/static key infrastructure. Raw variants avoid per-CPU instrumentation to remain safe in real mode for kexec/kdump.
- Risks/study notes: call wrappers manually shuffle arguments/return buffers across volatile registers and stack slots; ABI correctness matters. Clearing `PACASRR_VALID` after each call is part of exception recovery state hygiene.
