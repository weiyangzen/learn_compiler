# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_irq.h

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_irq.h`
- Purpose: small interface header for doorbell firing and IRQ lifecycle.
- Important symbols: prototypes for `ipc_doorbell_fire`, `ipc_release_irq`, `ipc_acquire_irq`.
- Dependencies/integration: used by PCIe and PM layers to fire device/HPDA/sleep interrupts.
- Risks/study notes: no logic here; the important context is that doorbell IRQ numbers are defined in `iosm_ipc_protocol.h`.
