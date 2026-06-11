# Research: sources/bpf-next/drivers/misc/mei/hw-txe-regs.h

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hw-txe-regs.h`
Purpose: register and timeout definitions for TXE/SeC-style MEI hardware using separate SEC and bridge BARs.

Important symbols/configuration:
- Timeouts such as `SEC_ALIVENESS_WAIT_TIMEOUT`, `SEC_READY_WAIT_TIMEOUT`.
- BAR indices `SEC_BAR`, `BRIDGE_BAR`.
- IPC register offsets for input/output doorbells, payload RAM, interrupt status/mask, readiness/aliveness HICR/SICR registers.
- Flattening constants for high-level interrupt hierarchy and payload size (`PAYLOAD_SIZE` = 64 bytes).

Dependencies:
- Used by `hw-txe.c` and `hw-txe.h`.

Integration role:
- Describes the alternate transport ABI distinct from classic `H_CSR`/ring-buffer ME hardware.

Risks:
- This interface depends on coordination across two BAR spaces and explicit readiness/aliveness handshakes; wrong register ordering would desynchronize host and firmware.

Study notes:
- TXE uses fixed payload RAM plus doorbells, not the circular buffer model used by `hw-me.c`.
