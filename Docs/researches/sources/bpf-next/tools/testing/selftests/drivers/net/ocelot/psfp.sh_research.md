# Research: sources/bpf-next/tools/testing/selftests/drivers/net/ocelot/psfp.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/ocelot/psfp.sh`
- Purpose: validates Ocelot PSFP gate control behavior using time-aware scheduled traffic.
- Important symbols/config: `PSFP()` returns chain 30000, gate schedule alternates OPEN/CLOSE every 5 ms within a 10 ms cycle, uses `isochron`, `ptp4l`, `phc2sys`, and ETF offload on priority 6.
- Integration role: installs an ingress gate action in hardware, synchronizes clocks, transmits scheduled VLAN traffic, and checks whether packets are received only in the OPEN slot.
- Dependencies: `tc_common.sh`, `lib.sh`, `tsn_lib.sh`, `ptp4l`, `phc2sys`, `isochron`, `tc`, `bridge`.
- Risks: highly time-sync sensitive; comments note hardware/topology assumptions; failures may stem from synchronization drift rather than gate logic.
- Study notes: this is the timing-heavy TSN test in the subset; the debug helpers explain how to inspect wrongly dropped/received packets.
