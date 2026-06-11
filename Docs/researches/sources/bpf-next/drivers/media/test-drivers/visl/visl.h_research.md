# Research: sources/bpf-next/drivers/media/test-drivers/visl/visl.h

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/visl/visl.h`
- Purpose: primary shared VISL data model and global declarations.
- Important symbols/config: `VISL_NAME`, `TPG_STR_BUF_SZ`, `struct visl_dev`, `struct visl_ctx`, `struct visl_coded_format_desc`, `struct visl_ctrl_desc`, `enum visl_codec`, debug macros `dprintk`/`frame_dprintk`, extern module-parameter globals.
- Dependencies/integration/risk: pulls together debugfs, list, V4L2 control/device, and TPG dependencies. Study note: this is the best starting point for understanding per-device vs per-filehandle state and how tracing/debugfs fields disappear under config guards.
