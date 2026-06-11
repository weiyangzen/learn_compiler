# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_sp.c

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_sp.c`
Purpose: host-side construction and control of SP/ISP pipeline execution state. It owns global mutable staging objects (`sh_css_sp_group`, `sh_css_sp_stage`, `sh_css_isp_stage`, `per_frame_data`), converts host `ia_css_pipeline_stage`/`ia_css_frame` state into SP-visible DMEM/DDRx layouts, pushes command/state blocks, manages buffer descriptors, and starts SP execution.

Important symbols/configuration: `store_sp_stage_data`, `sh_css_sp_init_pipeline`, `sh_css_sp_start_raw_copy`, `sh_css_sp_start_isys_copy`, `sh_css_sp_start_isp`, `sh_css_write_host2sp_command`, `sh_css_update_host2sp_*`, IRQ mask helpers, and `sp_running`. Dependencies span nearly the entire AtomISP CSS subsystem: binaries, buffers, MMU/MMIO helpers, event/queue APIs, firmware descriptors, input formatter config, and Bayer I/O configuration.

Integration role: this is the orchestration layer between high-level pipeline assembly and low-level SP firmware consumption. Risks/study notes: it is highly stateful and global, mixes per-thread/per-pipe data with process-wide globals, has many format whitelists and manual copies, and contains explicit FIXME/temporary paths (`delay_frames` nullability, per-pipe DPC workaround, preview downscale workaround) that are good bug-hunting entry points.
