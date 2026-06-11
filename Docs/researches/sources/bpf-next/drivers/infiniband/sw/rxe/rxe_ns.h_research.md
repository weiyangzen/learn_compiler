# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_ns.h

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_ns.h`
- Purpose: Header for per-netns RXE socket accessors and namespace registration.
- Important symbols: `rxe_ns_pernet_sk4()/set_sk4()`, IPv6 variants, `rxe_namespace_init()/exit()`.
- Dependencies/config: Provides inline IPv6 stubs when `CONFIG_IPV6` is disabled.
- Integration role: Lets transport code use IPv6 conditionally without scattering `#ifdef`s into callers.
- Risks/study notes: Header is straightforward; correctness depends on callers respecting socket lifetime and RCU expectations.
