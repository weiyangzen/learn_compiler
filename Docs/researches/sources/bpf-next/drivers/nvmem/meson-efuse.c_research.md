# Research: sources/bpf-next/drivers/nvmem/meson-efuse.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/meson-efuse.c`
Purpose: secure-monitor-backed Meson GX eFuse provider.

Important symbols: `meson_efuse_read()` / `_write()` dispatch to `meson_sm_call_read()` / `_write()` using `SM_EFUSE_READ` and `SM_EFUSE_WRITE`; probe queries maximum user size from secure monitor and registers a byte-addressable provider.

Dependencies/integration: requires a `secure-monitor` phandle, Meson SM firmware handle, and enabled efuse gate clock.

Risks/study notes: all actual access semantics live in firmware; kernel side mainly marshals requests. The provider is writable when firmware supports it, so policy is external.
