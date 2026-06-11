# Research: sources/bpf-next/drivers/media/platform/microchip/microchip-sama5d2-isc.c

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/microchip/microchip-sama5d2-isc.c`
SoC-specific glue for the SAMA5D2 ISC. It supplies output/input format tables, gamma table, DT endpoint parsing for parallel/BT656 sensors, product-specific module configuration callbacks (`config_csc/cbc/cc/rlp/...`), clock requirements (`ispck_required = true`), and the platform probe/remove/runtime-PM paths. Integration role: it instantiates `struct isc_device`, fills in all function hooks and offsets, initializes the shared pipeline/clock/core helpers, registers async sensor notifiers, and finally enables both `hclock` and exported `ispck`. Risks/study notes: `isc_sama5d2_config_rlp()` contains a hardware quirk translating YCYC to YYCC for this SoC, which is important for YUV debugging; error unwinding mixes shared cleanup, v4l2 unregister, and clock teardown, so probe failure paths should be reviewed for balance.
