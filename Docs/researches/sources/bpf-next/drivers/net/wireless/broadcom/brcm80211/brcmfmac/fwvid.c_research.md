# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwvid.c

Source group: `group-002785-3d5c8de92064`
Grouped report: `Docs/researches/groups/group-002785-3d5c8de92064_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwvid.c`
- Purpose: firmware-vendor dispatch layer; it maps a bus-selected firmware vendor enum to a vendor-specific ops table and, in modular builds, loads/unloads the matching vendor module.
- Important symbols: `struct brcmf_fwvid_entry`, global `fwvid_list[]`, attach/detach helpers, and the exported registration APIs `brcmf_fwvid_register_vendor()` / `brcmf_fwvid_unregister_vendor()`.
- Dependencies/integration: depends on vendor op providers from `wcc/vops.h`, `cyw/vops.h`, and `bca/vops.h`; `brcmf_pub->vops` becomes the indirection point used by the rest of the driver.
- Risks: module mode has subtle lock/completion choreography around `request_module()` and `complete_all()`, plus forced `brcmf_bus_remove()` on unregister for all active devices of that vendor. Built-in mode bypasses all of that and binds ops statically.
- Study notes: there are effectively two implementations in one file, split by `IS_MODULE(CONFIG_BRCMFMAC)`. Trace attach first, then compare register/unregister behavior to understand hot-unplug semantics.
