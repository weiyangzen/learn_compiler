# Research: sources/bpf-next/drivers/gpu/drm/loongson/Makefile

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/Makefile`
Purpose: object manifest for the Loongson DRM module. It groups the driver into benchmarking, CRTC, debugfs, core driver, GEM/TTM, PLL, I2C, IRQ, output, plane, probe, and module entrypoint objects, then links them into `loongson.o`. Integration role: the file makes the architecture clear: `lsdc_*` is the controller implementation, while `loongson_*` provides chip description and module glue.
