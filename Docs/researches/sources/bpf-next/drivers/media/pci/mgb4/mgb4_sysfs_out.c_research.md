# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_sysfs_out.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_sysfs_out.c`
- **Purpose/integration:** Sysfs control surface for MGB4 output devices. It manages output source selection, timing/resolution knobs, porch/polarity values, color mapping, FPDL3 output width, and pixel-clock programming via `mgb4_cmt_set_vout_freq()`.
- **Risks/study notes:** `video_source_store()` is the most coordination-heavy path: it uses the global `io_reconfig` bit and checks every VIN/VOUT queue before rewiring loopback/source topology. Many setters bypass queue locking by design; source, size, and pclk changes do take stronger busy checks.
