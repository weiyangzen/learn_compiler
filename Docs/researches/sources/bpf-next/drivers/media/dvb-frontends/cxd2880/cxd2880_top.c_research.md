# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_top.c

Source group: `group-002110-f149ababf3ba`
Grouped report: `Docs/researches/groups/group-002110-f149ababf3ba_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_top.c`
- Purpose: top-level DVB-T/T2 frontend wrapper for Sony CXD2880, bridging Linux `dvb_frontend_ops` to Sony demod/tuner integration, SPI transport, tune sequencing, lock/status reads, and BER/packet statistics.
- Important symbols: `struct cxd2880_priv` holds hardware objects, tune parameters, cached measurement intervals, and last status; `cxd2880_attach()` wires SPI IO and validates chip ID; `cxd2880_set_frontend()`, `cxd2880_tune()`, `cxd2880_read_status()`, and `cxd2880_get_frontend*()` are the main DVB entry points.
- Dependencies: heavy reliance on sibling Sony support layers (`cxd2880_tnrdmd_*`, monitor helpers, SPI IO/device helpers, integration init) plus kernel DVB core, `spi`, `mutex`, `jiffies`, and `intlog2`.
- Integration role: this is the Linux-facing adaptation layer. It translates `dtv_property_cache` fields into Sony-specific tune structs, sets demod config registers, and exposes lock/SNR/strength/error counters in DVB API formats.
- Risks: `cxd2880_post_bit_err_t()` computes validity using local `bit_error` that is never assigned, so its range check is effectively dead and likely meant to use `*post_bit_err`; many `cxd2880_tnrdmd_set_cfg()` return values are ignored in BER-period setup; register access logic is highly stateful and depends on correct `delivery_system`, `state`, and SPI mutex discipline.
- Study notes: BER/packet counters are polled on dynamic intervals derived from modulation/bandwidth/L1/TPS state, not fixed periods; DVB-T and DVB-T2 paths are separate almost everywhere; `read_ber()` is a stub and real counter exposure happens through the newer DVB stats fields in `dtv_property_cache`.
