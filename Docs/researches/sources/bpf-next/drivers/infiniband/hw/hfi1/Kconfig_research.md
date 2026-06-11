# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/Kconfig

Source group: `group-001979-522fd320dae1`
Grouped report: `Docs/researches/groups/group-001979-522fd320dae1_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/Kconfig`
Purpose: kernel configuration entry points for the HFI1 driver and two SDMA-focused debug toggles.

Important symbols/configuration:
- `CONFIG_INFINIBAND_HFI1` is the main tristate for “Cornelis OPX Gen1 support”.
- Hard dependencies: `X86_64`, `INFINIBAND_RDMAVT`, `I2C`, and `!UML`.
- Selected subsystems: `MMU_NOTIFIER`, `CRC32`, `I2C_ALGOBIT`.
- Debug knobs: `HFI1_DEBUG_SDMA_ORDER` and `SDMA_VERBOSITY`, both default `n` and gated by `INFINIBAND_HFI1`.

Dependencies:
- This driver only builds in a fairly specific kernel/hardware environment; the Kconfig explicitly ties it to RDMA core support plus x86_64 and I2C support.

Integration role:
- Controls whether the entire `hfi1.o` aggregation is built and exposes optional debugging features for SDMA ordering and verbosity.

Risks:
- Debug options are easy to overlook because they are separate booleans; behavior differences in SDMA testing may depend on kernel config, not runtime state.
- The x86_64-only dependency is a hard portability boundary.

Study notes:
- Use this with the Makefile to understand which HFI1 sources are even reachable in a given build.
- The selects hint that memory invalidation and firmware/I2C paths matter for this driver family.
