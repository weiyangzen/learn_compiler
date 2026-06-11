# Research: sources/bpf-next/drivers/char/hw_random/intel-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/intel-rng.c`
- Purpose: Legacy Intel chipset RNG driver with optional firmware hub detection and direct access to fixed MMIO/flash windows.
- Important symbols: RNG register layout at fixed `INTEL_RNG_ADDR`, FWH detection machinery (`intel_rng_hw_init`, `stop_machine`, BIOS/FWH config bytes), `intel_rng_init()` enabling hardware.
- Dependencies: PCI host bridge IDs, fixed physical mappings for RNG and FWH, `stop_machine` to safely issue flash read-ID cycles, hwrng core.
- Integration role: Old pre-PCI-driver style chipset probe that verifies presence of Intel 82802/FWH environment before exposing the RNG.
- Risks: Extremely platform-specific and timing-sensitive; fixed physical addresses and firmware-space poking are fragile; `no_fwh_detect` can bypass safety checks; singleton global state only.
- Study notes: This is one of the most invasive legacy drivers in the set because it temporarily repurposes firmware hub address space.
