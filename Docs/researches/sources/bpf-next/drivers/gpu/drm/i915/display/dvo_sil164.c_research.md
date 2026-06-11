# Research: sources/bpf-next/drivers/gpu/drm/i915/display/dvo_sil164.c

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/dvo_sil164.c`
- Purpose: DVO driver for the Silicon Image `SIL164` TMDS transmitter on the Intel DVO bus.
- Important symbols: register/bit definitions for ID, power, sync, hotplug, PLL filter (`SIL164_REG8/9/C`), `struct sil164_priv`, I2C helpers, `sil164_dump_regs()`, and `sil164_ops`.
- Behavior: `sil164_init()` probes low VID/DID bytes; `sil164_detect()` uses `SIL164_9_HTPLG`; `sil164_mode_valid()` accepts everything; `sil164_mode_set()` only writes a minimal control setup instead of per-mode timing programming.
- Dependencies: same DVO/I2C/DRM stack as the NS2501 driver; no local timing tables.
- Integration role: lightweight DVO encoder backend that relies on external mode setup already being sufficient for this transmitter.
- Risks: no detailed mode validation, minimal programming, and only low-byte ID checking; `dpms()`/`get_hw_state()` treat `SIL164_8_PD` as the live power bit, so semantics depend on the chip definition being correct.
- Study notes: compared with `dvo_ns2501.c`, this driver is much closer to a plain TMDS bridge with little internal state and almost no reverse-engineered tuning.
