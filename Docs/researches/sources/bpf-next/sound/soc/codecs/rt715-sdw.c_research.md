# Research: sources/bpf-next/sound/soc/codecs/rt715-sdw.c

Source group: `group-004318-79007a7f543a`
Grouped report: `Docs/researches/groups/group-004318-79007a7f543a_research.md`

## `sources/bpf-next/sound/soc/codecs/rt715-sdw.c`
- Purpose: SoundWire transport/regmap driver for the non-SDCA RT715 path. It translates HDA-style and indexed accesses onto the low-level SoundWire register window, exposes slave properties, and manages suspend/resume sync.
- Important symbols: `rt715_sdw_read()` and `rt715_sdw_write()` decode register classes by address range/mask and issue the required multi-step SDW transactions; `rt715_regmap` uses those hooks as a 24-bit-register/32-bit-value regmap; `rt715_slave_ops` wires `read_prop`, `update_status`, and `bus_config`.
- Configuration/data model: `read_prop()` advertises source ports `4` and `6`; `bus_config()` caches bus params and calls `rt715_clock_config()`; PM resume syncs cached regions `0x3000..0x8fff` and `0x752039`.
- Dependencies: `rt715.h` for legacy register macros, `rt715-sdw.h` for defaults, SoundWire core, regmap, and the component-side `rt715_init()/rt715_io_init()`.
- Integration role: `rt715_sdw_probe()` creates both the raw SDW regmap and the translated logical regmap, then hands control to `rt715_init()` in the codec file.
- Risks: the address-decoding logic is highly table/mask driven; a wrong mask branch can silently talk to the wrong transport sequence. `rt715_sdw_read()` writes bytes derived from incoming `*val` before reading response data in some paths, which makes the helper sensitive to caller expectations and hard to reason about.
- Study notes: this file is the transport glue for the older verb-based RT715 codec; compare with `rt715-sdca.c` to separate transport concerns from codec-control logic.
