# Research: sources/bpf-next/arch/um/Kconfig

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/Kconfig`
Purpose: top-level UML architecture configuration. It defines the base `UML`/`MMU` arch symbols, wiring to generic kernel capabilities, memory/linking behavior, optional host integration like `HOSTFS`/`MCONSOLE`, and UML-only features such as time-travel mode.

Important symbols/configuration: `UML` selects many generic arch capabilities; `SMP` is gated by `UML_SUBARCH_SUPPORTS_SMP`; `STATIC_LINK` toggles static vs shared linking and drives `LD_SCRIPT_*`; `UML_TIME_TRAVEL_SUPPORT` and `UML_MAX_USERSPACE_ITERATIONS` control deterministic/test execution mode; `KERNEL_STACK_ORDER`, `PGTABLE_LEVELS`, and `KASAN_SHADOW_OFFSET` tune runtime layout.

Dependencies/integration: includes `arch/$(HEADER_ARCH)/um/Kconfig`, then `arch/um/drivers/Kconfig`, then power-management Kconfig. Driver build behavior in later Makefiles depends on many of these symbols (`HOSTFS`, `MCONSOLE`, `UML_RTC`, `UML_PCI*`, `UML_DMA_EMULATION`, etc.).

Risks/study notes: several options encode non-obvious host/runtime constraints, especially `STATIC_LINK` vs NSS/networking and `UML_TIME_TRAVEL_SUPPORT` vs `SMP`/benchmarking. The `ARCH_HAS_GCOV_PROFILE_ALL` select contains a compiler-version workaround that is easy to overlook when debugging missing coverage support.
