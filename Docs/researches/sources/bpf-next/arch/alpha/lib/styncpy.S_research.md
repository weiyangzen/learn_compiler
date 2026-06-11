# Research: sources/bpf-next/arch/alpha/lib/styncpy.S

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/alpha/lib/styncpy.S`
Same pattern as `stycpy.S`, but for `strncpy`, `strncat`, and `stxncpy` variants. It selects EV67/EV6 optimized implementations through `CONFIG_ALPHA_EV67` and `CONFIG_ALPHA_EV6`. Risk is mostly build-time: object contents and symbol resolution change entirely via includes, so debugging requires following the selected include path.
