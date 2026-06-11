# Research: sources/bpf-next/arch/hexagon/lib/memcpy.S

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/lib/memcpy.S`
Purpose: full optimized assembly `memcpy` for arbitrary alignment and size. Key items: multiple fast paths for tiny copies, aligned 8-byte copies, prolog/kernel/epilog loops with `valignb`, prefetch (`dcfetch`), zero-reserve (`dczeroa`), and careful comments explaining evolution and bug fixes. Dependencies/integration: declared in `asm/string.h`, exported to modules, and used widely. Risks/study: highly tuned and complex; comments document prior overread/underwrite bugs, so boundary handling is the main study area.
