# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_dec0_cmd_masks.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_dec0_cmd_masks.h`
Bitfields for `DCORE0_DEC0_CMD` (`VSI_CMD` prototype), which appears to be a firmware-visible command processor/decoder interface implemented as software registers (`SWREG*`). Key groups are version/build metadata (`SWREG0-1`), external interrupt source/gating, command execution pointers and counts, AXI traffic counters, live AXI handshake/state exposure (`SWREG15`), control/reset/start (`SWREG16`), interrupt status/enable (`SWREG17-18`), timeout configuration, command-buffer execution address/length/ID, AXI IDs/burst configuration, and dummy scratch registers. Dependency is on the matching regs header. Integration role is driver-to-decoder command submission and health/telemetry control. Risks are semantic overload: `SWREG*` names hide distinct purposes, so consumers must map each register carefully; `SWREG15` and `SWREG16` combine many unrelated control/state bits.
