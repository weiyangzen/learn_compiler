# Research: sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x02_uclass.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x02_uclass.h`
Tegra114 uclass field definitions, adding visible support for `LOAD_SYNCPT_PAYLOAD_32` and `WAIT_SYNCPT_32`. Integration role: enables the wider wait path used in `submit_wait()` for `HOST1X_HW >= 2`. Study note: also contains the duplicate `INDROFFSET_F` macro pattern.
