# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/isph3a_af.c

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isph3a_af.c`
- Purpose: implements the H3A autofocus statistics engine using the same `ispstat` framework pattern as AEWB.
- Important symbols/config: `h3a_af_setup_regs()`, `h3a_af_validate_params()`, `h3a_af_set_params()`, `h3a_af_get_buf_size()`, `h3a_af_ioctl()`, `h3a_af_ops`. Hardware programming covers paxel geometry, IIR coefficients, focus-value mode, A-law, median filter, and buffer-start register.
- Dependencies: uses `ispstat` core helpers and AF config definitions/macros from `linux/omap3isp.h` and `isph3a.h`.
- Integration role: exposes autofocus statistics as a V4L2 subdevice/event source and manages H3A AF register state transitions around streaming.
- Risks: `h3a_af_set_params()` uses a sequence of early `goto out` checks, so any first detected difference causes a full `memcpy` of the user config; that is intentional but easy to misread as incomplete comparison logic. The visible “Hack” rejects paxel area `12` when more than 9 windows due to known corruption, so hardware quirks are baked into validation.
- Study notes: coefficient programming packs two 12-bit values per register for indices 0..9, with index 10 written separately. Buffer size is simply paxel count times `OMAP3ISP_AF_PAXEL_SIZE`, unlike AEWB’s more irregular layout.
