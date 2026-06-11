# Research: sources/bpf-next/drivers/leds/leds-powernv.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-powernv.c`
- Purpose: PowerNV firmware-backed LED driver that maps OPAL slot LEDs into Linux LED class devices.
- Important symbols/config: `led_type_map` from OPAL slot LED types to names (`identify`, `fault`, `attention`), `powernv_led_common`, per-LED `loc_code`.
- Core behavior: brightness set/get translate to OPAL `opal_leds_set_ind()` / `opal_leds_get_ind()` calls; set path uses async OPAL tokens and waits for completion under a global mutex.
- Integration role: OF platform driver matching `ibm,opal-v3-led`; probe looks up `/ibm,opal/leds` and registers one LED classdev per listed LED type under each child location code.
- Dependencies: OPAL firmware API, OF property walking (`led-types` string list), LED core.
- Risks/study notes: unload intentionally does not reset hardware LEDs because firmware and service processor can own state; classdev names are built as `loc_code:type`, so location-code stability matters for userspace.
