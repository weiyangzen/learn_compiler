# Research: sources/bpf-next/drivers/input/gameport/emu10k1-gp.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/gameport/emu10k1-gp.c`
- Purpose: PCI driver exposing SB Live/Audigy family gameport hardware as a `struct gameport`.
- Important symbols: `struct emu`, PCI ID table `emu_tbl`, lifecycle pair `emu_probe()`/`emu_remove()`.
- Dependencies: PCI core, legacy I/O region reservation, generic gameport allocation/registration APIs.
- Integration role: creates one gameport backed by BAR0 I/O space, names it `"EMU10K1"`, then higher-level gameport protocol drivers can bind to it.
- Risks/study notes: simple driver with no custom read/open callbacks, so it relies on gameport defaults; teardown uses `release_region()` and `pci_disable_device()`, making resource ownership straightforward.
