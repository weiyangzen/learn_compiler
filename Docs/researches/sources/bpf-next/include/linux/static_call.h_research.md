# Research: sources/bpf-next/include/linux/static_call.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/static_call.h`
- Purpose / key symbols / deps: static-call API and implementation dispatch. Exposes declaration/definition/update/query/export macros, runtime init hooks, arch transformation hook, NULL/RET0 specializations, and three implementation tiers: inline-patched arch support, trampoline-only arch support, or generic function-pointer fallback. Depends on CPU hotplug locking, `static_call_types.h`, and optional `asm/static_call.h`.
- Integration / risks / study notes: this is performance- and tooling-sensitive infrastructure; inline mode relies on objtool/compiler-plugin generated `.static_call_sites` data and may patch callsites/trampolines at runtime. Risks are conditional NULL-call semantics (`static_call_cond()` required for nullable targets), architecture-ABI dependence of `RET0`, and differing symbol export surfaces between full and trampoline-only exports.
