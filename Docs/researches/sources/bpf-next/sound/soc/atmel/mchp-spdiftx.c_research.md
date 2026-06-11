# Research: sources/bpf-next/sound/soc/atmel/mchp-spdiftx.c

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/atmel/mchp-spdiftx.c`
- Purpose: playback-only S/PDIF transmitter driver with DMA audio output and writable IEC958 channel-status/user-data controls.
- Important symbols: `struct mchp_spdiftx_mixer_control` holds 192-bit channel status and user data arrays under a spinlock; `hw_params()` derives multichannel mode, sample width, AES3 sample-frequency code, DMA burst, and sets `gclk = rate * 128`.
- Dependencies/integration: runtime PM + `regmap` + DMAengine PCM; control writes either push metadata immediately when idle or arm `CSRDY/UDRDY` interrupts so the ISR updates registers safely while TX is running.
- Risks: visible typo `GENAMSK` in `SPDIFTX_MR_MULTICH_MASK`; format bitmap advertises `U16_BE` while `hw_params()` handles `S16_BE`; the `mchp_spdiftx_ctrls[]` mask-control initializer contains a malformed `.access` initializer as shown, which looks compile-broken or at least misinitialized.
- Study notes: the driver intentionally serializes metadata writes against start/stop with a spinlock because channel-status/user-data updates share the same hardware window as trigger transitions.
