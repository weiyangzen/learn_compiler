# Research: sources/bpf-next/drivers/media/pci/zoran/videocodec.c

Source group: `group-002177-e2e5f35a6eac`
Grouped report: `Docs/researches/groups/group-002177-e2e5f35a6eac_research.md`

## `sources/bpf-next/drivers/media/pci/zoran/videocodec.c`
- Purpose: implements an internal codec registry/attachment bus between the Zoran master device and codec/VFE helper drivers.
- Important symbols/config: global singly linked `codeclist_top`; `videocodec_register/unregister()` manage codec templates; `videocodec_attach()` clones a matching template with `kmemdup()`, runs `setup()`, and tracks live instances in `attached_list`; `videocodec_detach()` calls `unset()` and removes the instance.
- Dependencies/integration: uses `videocodec.h` interfaces and Zoran logging helpers derived from `master->data`; debugfs dumping is provided by `videocodec_debugfs_show()`.
- Risks: global registry has no explicit locking, so it assumes serialized init/teardown/use; attach matching is only by flag subset, then callers separately verify `codec->type`; failure cleanup is manual.
- Study notes: this is not a generic kernel bus, just a lightweight in-driver plugin system used by `zoran_card.c` to wire controller, codec, and VFE together.
