## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for `gc_9_2_1`. It defines C preprocessor constants for register field shifts and masks, mostly for graphics-core performance monitoring, RLC control/status, power gating, clock gating, SPM sampling, and GPU virtualization counters. There is no executable logic here; its purpose is to let driver code construct and decode 32-bit MMIO register values without hard-coded bit literals.

Important symbol patterns:

- `*_SHIFT` constants give bit offsets.
- `*_MASK` constants give the field mask, usually suffixed with `L`.
- Register groups are introduced by comments such as `//CP_PERFMON_CNTL`, `//SQ_PERFCOUNTER_CTRL`, and address-block markers like `// addressBlock: gc_rlcpdec`.
- Repeated performance counter select registers appear for many GPU blocks: `CPF`, `CPC`, `GRBM`, `WD`, `IA`, `VGT`, `PA_SU`, `PA_SC`, `SPI`, `SQ`, `SX`, `GDS`, `TA`, `TD`, `TCP`, `TCC`, `TCA`, `CB`, `DB`, `RMI`, `ATC_L2`, and `MC_VM_L2`.
- RLC-related definitions cover control/status, safe mode, timers, SPM ring setup, power gating, clock/count sampling, SERDES read/write control, scratch/general registers, SMU messaging, and interrupt state.

Dependencies are implicit: this header depends on consumers knowing the matching register addresses from companion AMD ASIC register headers. The constants are meant to be paired with register names/offsets elsewhere and used with bitfield helpers or manual `(value << SHIFT) & MASK` operations. It does not include other headers in the visible chunk and defines no types, functions, enums, or structs.

Integration role: this file is ABI/binary-tooling-relevant because these masks describe the hardware programming interface for GC 9.2.1. Driver code using these definitions writes exact bit layouts into GPU registers for profiling, power management, firmware/RLC coordination, virtualization counters, and low-level diagnostics. A wrong value here can misprogram hardware even if the C code compiles.

Notable risks:

- The chunk starts mid-definition and ends with a truncated `RLC_GPM_LOG_CONT__CONT_MASK`, so this is only a partial file view.
- Many register layouts are similar but not identical. Example: some `*_PERF_SEL` fields are 8 bits, some 9 bits, some 10 bits; `TA/TD` use `0x0003FC00L` for secondary selectors, while many others use `0x000FFC00L`.
- Some paired `SELECT1` registers have mode field ordering differences, e.g. `TCC_PERFCOUNTER0_SELECT1` uses `PERF_MODE2` at shift `0x18` and `PERF_MODE3` at `0x1c`, while other blocks often name the `0x18` field `PERF_MODE3`.
- Reserved masks are explicitly defined and sometimes cover most of the register. Consumers should preserve reserved bits unless hardware documentation or existing driver code says otherwise.
- Power/clock/RLC control fields such as `RLC_PG_CNTL`, `RLC_CGCG_CGLS_CTRL`, `RLC_MGCG_CTRL`, and `RLC_SERDES_WR_CTRL` are sensitive hardware-control surfaces; accidental writes can affect GPU power state, firmware operation, or register access paths.

Study notes: read this as a hardware map, not application logic. Group constants by register prefix first, then by subsystem: CP/GRBM for command/perf control, SQ/SPI/PA/CB/DB/TCP/TCC/TCA for graphics pipeline counters, RLC/SPM for firmware-managed sampling and power control, and ATC/MC VM L2 for memory/translation performance counters. When tracing use sites, search for the full register basename, not just a field name, because field names like `PERF_SEL`, `ENABLE`, `CLEAR`, and `RESERVED` repeat heavily across unrelated registers.
