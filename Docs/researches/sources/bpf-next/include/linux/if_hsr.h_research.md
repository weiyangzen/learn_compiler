# Research: sources/bpf-next/include/linux/if_hsr.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_hsr.h`
- Purpose: shared definitions for HSR/PRP redundant Ethernet support.
- Important symbols: `enum hsr_version`, `enum hsr_port_type`, packed `struct hsr_tag`, `HSR_HLEN`, and helper APIs `is_hsr_master()`, `hsr_get_version()`, `hsr_get_port_ndev()`, `hsr_get_port_type()`.
- Dependencies/integration: uses `net_device` and build-time `CONFIG_HSR` stubs.
- Risks: stubbed helpers return `-EINVAL`/`ERR_PTR` when HSR is unavailable, so callers must not assume runtime support. Tag layout is wire-format sensitive.
- Study notes: the comment clarifies an important implementation detail: the kernel treats Ethernet header creation and HSR tag insertion separately.
