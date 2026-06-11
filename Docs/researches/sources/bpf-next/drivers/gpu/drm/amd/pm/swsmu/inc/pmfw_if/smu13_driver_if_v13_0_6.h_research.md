# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_6.h

Source group: `group-001599-4f47cfb7e9cc`
Grouped report: `Docs/researches/groups/group-001599-4f47cfb7e9cc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_6.h`
- Specialized SMU13.0.6 helper header, not a full PP/metrics ABI. It mainly defines software I2C transport, error-code namespaces, reduced PP clock IDs, AVFS debug-table slices, and thermal/MCA interrupt flags.
- Important symbols: `SMU13_0_6_DRIVER_IF_VERSION`; `I2cSpeed_e` with explicit unsupported legacy modes; `ERR_CODE_e`; `GC_ERROR_CODE_e`; `SwI2cRequestExternal_t`; `PPCLK_e`; `AvfsDebugTableAid_t`; `AvfsDebugTableXcd_t`; IH thermal interrupt constants and MCA clear flags.
- Dependencies/integration: comments reference `SMC_MSG_TransferTable*`, but the table ID macros are commented out here, implying this header supplements another contract rather than standing alone. Error enums appear to map directly to hardware/MCA sources.
- Risks: partial scope is the main hazard. Consumers that treat this like the other full `smu13_driver_if_*` headers will miss critical table definitions. Enum values are effectively ABI with hardware error routing, so renumbering would be dangerous.
- Study notes: the split AVFS tables (`Aid` vs `Xcd`) and expanded error taxonomy suggest this header supports chiplet/accelerator-class diagnostics more than general client power management.
