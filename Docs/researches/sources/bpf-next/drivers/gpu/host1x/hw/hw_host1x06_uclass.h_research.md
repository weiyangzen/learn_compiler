# Research: sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x06_uclass.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x06_uclass.h`
Tegra186 uclass field definitions. Important change versus older generations is wider syncpoint index/condition encoding (`INDX` 10 bits, `COND` shifted by 10). Integration role: required for correct opcode packing on SoCs with more syncpoints.
