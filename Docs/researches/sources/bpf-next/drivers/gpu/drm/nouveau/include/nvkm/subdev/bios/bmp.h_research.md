# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/bmp.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/bmp.h`
Inline accessors for older BMP BIOS tables. `bmp_version()`, `bmp_mem_init_table()`, `bmp_sdr_seq_table()`, and `bmp_ddr_seq_table()` read offsets conditionally based on BMP version. Integration role is compatibility with older BIOS layouts. Risk is low but offset constants are hardcoded.
