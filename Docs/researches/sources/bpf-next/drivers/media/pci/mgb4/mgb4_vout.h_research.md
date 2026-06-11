# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_vout.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_vout.h`
- **Purpose/integration:** Defines VOUT register layout, per-output static config, and runtime `mgb4_vout_dev` with v4l2/vb2 objects, current width/height/freq/padding, serializer client, and debugfs regset.
- **Risks/study notes:** The `freq` field stores the quantized clock actually chosen by the CMT layer, not necessarily the last requested frequency.
