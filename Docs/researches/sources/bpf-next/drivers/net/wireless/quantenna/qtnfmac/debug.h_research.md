# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/debug.h

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/debug.h`
This header provides the debugfs API plus `CONFIG_DEBUG_FS` no-op stubs so call sites do not need `#ifdef`s. Its role is purely build-time abstraction between always-on driver code and optional debugfs support. Risk is low, but failures or absence of debugfs are intentionally silent.
