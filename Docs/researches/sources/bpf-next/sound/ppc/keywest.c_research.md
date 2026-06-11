# Research: sources/bpf-next/sound/ppc/keywest.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/ppc/keywest.c`
- Purpose: shared Keywest I2C glue for PowerMac audio codecs/controllers.
- Important symbols: global `keywest_ctx` and `keywest_probed`; `snd_pmac_keywest_init()` registers a small I2C driver and, if necessary, instantiates a `"keywest"` client on matching `"mac-io"` adapters; `snd_pmac_tumbler_post_init()` invokes the codec-specific `init_client`.
- Dependencies: Linux I2C core, `pmac_keywest` definition from `pmac.h`, and codec-specific callbacks stored in that struct.
- Integration role: common transport layer for DACA and visible Tumbler post-init flow; centralizes binding and cleanup.
- Risks: only one global `keywest_ctx` is supported, so concurrent users are excluded by design. `keywest_probed` is never visibly reset here, so reuse semantics depend on driver lifetime assumptions.
- Study notes: this is explicitly described as a hack around bus numbering/device instantiation. If `i2c-powermac` already created the device, this layer just captures the client.
