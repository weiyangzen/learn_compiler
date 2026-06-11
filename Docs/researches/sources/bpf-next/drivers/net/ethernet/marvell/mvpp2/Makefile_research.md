# Research: sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/Makefile

Source group: `group-002528-a6e8a8719d90`
Grouped report: `Docs/researches/groups/group-002528-a6e8a8719d90_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/Makefile`
- Purpose: Kbuild aggregation for the Marvell PPv2 driver.
- Important symbols/configuration: `obj-$(CONFIG_MVPP2) := mvpp2.o` builds a composite object. `mvpp2-y` always includes `mvpp2_main.o`, `mvpp2_prs.o`, `mvpp2_cls.o`, `mvpp2_debugfs.o`; `mvpp2_tai.o` is added only under `CONFIG_MVPP2_PTP`.
- Integration role: shows classifier and debugfs support are not optional subfeatures once `CONFIG_MVPP2` is enabled, while PTP/TAI support is.
- Risks: none in logic, but it is the build-time proof that the interfaces in `mvpp2.h`, `mvpp2_cls.h`, and debugfs/PTP code are expected to link into one driver object.
- Study notes: useful for scoping the PPv2 subsystem into main datapath, parser, classifier/RSS, debugfs observability, and optional timestamping.
