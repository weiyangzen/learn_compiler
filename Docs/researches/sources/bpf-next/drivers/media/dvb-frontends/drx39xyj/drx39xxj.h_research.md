# Research: sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drx39xxj.h

Source group: `group-002112-f64602fcc782`
Grouped report: `Docs/researches/groups/group-002112-f64602fcc782_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drx39xxj.h`
- Purpose: thin public/private header for the DRX39xxJ frontend wrapper.
- Important symbols: `struct drx39xxj_state` holds the upstream `i2c_adapter`, a `drx_demod_instance *`, embedded `dvb_frontend`, an `i2c_gate_open` bit, and firmware handle. `drx39xxj_attach()` is the construction entrypoint.
- Dependencies: Linux DVB frontend headers and the much larger vendor API surface from `drx_driver.h`.
- Integration role: bridges Linux frontend conventions to the vendor DRX driver core instance.
- Risks: state embeds `struct dvb_frontend` directly rather than storing a pointer, so callers must respect allocation lifetime in the implementation. The trailing comment `/* DVB_DUMMY_FE_H */` is stale and misleading.
- Study notes: this file reveals the wrapper is fairly thin; most device logic is expected in the vendor driver layer rather than here.
