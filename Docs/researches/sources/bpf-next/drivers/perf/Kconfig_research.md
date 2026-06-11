# Research: sources/bpf-next/drivers/perf/Kconfig

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/perf/Kconfig`
Purpose: top-level perf-driver build configuration menu.

Important symbols/configuration: defines many `config` entries for architecture/vendor PMUs and uncore devices, including `ALIBABA_UNCORE_DRW_PMU`, `APPLE_M1_CPU_PMU`, `ARM_CCI_PMU`, `ARM_CCN`, `CXL_PMU`, `MESON_DDR_PMU`, and their dependency/select structure. It also includes subordinate menus via `source "drivers/perf/hisilicon/Kconfig"`, `arm_cspmu/Kconfig`, and `amlogic/Kconfig`.

Dependencies: Kconfig symbols from core kernel subsystems such as `PERF_EVENTS`, `ARM64`, `ACPI`, `PCI`, `CXL_BUS`, `RISCV_PMU`, etc.

Integration role: enables or disables the compilation units listed in `drivers/perf/Makefile`, and encodes platform constraints plus user-facing help text.

Risks: several entries use `COMPILE_TEST`, so code may build outside its native platform; indentation is inconsistent in a few help blocks but semantics are clear.

Study notes: for this subset, the relevant switches are `ALIBABA_UNCORE_DRW_PMU`, `MESON_DDR_PMU`, `APPLE_M1_CPU_PMU`, `ARM_CCI_PMU` with suboptions, and `ARM_CCN`.
