# Research: sources/bpf-next/drivers/tc/tc-driver.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tc/tc-driver.c`
- Purpose: provides generic TURBOchannel driver registration and device matching against the TC bus.
- Important symbols/config: exported `tc_register_driver()` / `tc_unregister_driver()` wrap driver core; `tc_match_device()` compares `name` and `vendor`; `tc_bus_type` defines the `tc` bus with `.match = tc_bus_match`.
- Dependencies: Linux driver core and `linux/tc.h`.
- Integration role: supplies the bus-side glue used by individual TC device drivers to bind against enumerated `tc_dev` instances.
- Risks: matching is exact string comparison on 8-byte PROM-derived names/vendors; no modalias or wildcard matching here.
- Study notes: very small API layer; most behavior is delegated to generic driver core once `tc_bus_type` is registered.
