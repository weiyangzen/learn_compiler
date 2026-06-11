# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/isph3a_aewb.c

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isph3a_aewb.c`
- Purpose: implements the H3A AEWB statistics subdevice on top of the generic `ispstat` framework: parameter validation, deferred register programming, enable/disable, ioctl dispatch, and initialization.
- Important symbols/config: `h3a_aewb_setup_regs()`, `h3a_aewb_validate_params()`, `h3a_aewb_set_params()`, `h3a_aewb_get_buf_size()`, `h3a_aewb_ioctl()`, `h3a_aewb_ops`. Configuration is translated into `ISPH3A_AEWWIN1`, `AEWINSTART`, `AEWINBLK`, `AEWSUBWIN`, `PCR`, and DMA buffer-start register writes.
- Dependencies: depends heavily on generic `ispstat` services (`omap3isp_stat_config`, `omap3isp_stat_request_statistics*`, `omap3isp_stat_enable`, `omap3isp_stat_init`, `omap3isp_stat_cleanup`, `omap3isp_stat_s_stream`) and AEWB config struct definitions from `linux/omap3isp.h`.
- Integration role: this module supplies per-frame AE/AWB statistics buffers/events to userspace while letting `ispstat` handle buffer/state management. Register writes are deferred until safe because many fields are busy-locked.
- Risks: `h3a_aewb_setup_regs()` silently returns when disabled, so pending updates wait until re-enable. Validation mutates user-supplied `buf_size` upward/downward. Recover configuration is minimally constructed and relies on validation to canonicalize it.
- Study notes: buffer size formula includes an extra black-data row and one unsaturated-count word per 8 windows. `config_counter`/`inc_config` tracking suggests `ispstat` exposes configuration versioning to userspace.
