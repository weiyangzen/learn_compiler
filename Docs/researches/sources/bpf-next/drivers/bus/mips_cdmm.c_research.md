# Research: sources/bpf-next/drivers/bus/mips_cdmm.c

Source group: `group-001078-1bae7b28f568`
Grouped report: `Docs/researches/groups/group-001078-1bae7b28f568_research.md`

## `sources/bpf-next/drivers/bus/mips_cdmm.c`
- Purpose: bus driver for MIPS Common Device Memory Map, including bus registration, early probing, per-CPU discovery, device enumeration, driver matching, and CPU hotplug integration.
- Important symbols: `mips_cdmm_bustype` defines the custom bus; `mips_cdmm_setup()` programs the CP0 `cdmmbase` register and tracks per-CPU bus state; `mips_cdmm_early_probe()` supports minimal early boot discovery; `mips_cdmm_bus_discover()` walks device register blocks and registers `mips_cdmm_device` instances; `BUILD_PERCPU_HELPER` / `BUILD_PERDEV_HELPER` macros synthesize glue so device callbacks execute on the owning CPU.
- Dependencies: uses MIPS-specific CP0/CDMM register access (`read_c0_cdmmbase`, `write_c0_cdmmbase`, hazards), OF resource lookup for default physical base selection, Linux bus/device core, and CPU hotplug APIs.
- Integration role: presents per-CPU CDMM devices as Linux bus devices while preserving the architectural requirement that device callbacks execute on the CPU whose in-core CDMM region they belong to.
- Risks: per-CPU initialization is lazy and tied to current CPU context, so callers must prevent migration exactly as the comments say. Discovery trusts ACSR fields for type/size/revision and steps DRBs accordingly; malformed hardware metadata could desynchronize enumeration. The magic sentinel `bus->phys == 1` represents “already failed,” which is compact but easy to miss.
- Study notes: the key design idea is that CDMM is not a normal shared MMIO bus; it is per-CPU state backed by in-core address mapping, hence the unusual work-on-CPU wrappers and hotplug callbacks.
