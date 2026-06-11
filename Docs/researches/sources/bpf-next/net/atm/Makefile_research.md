# Research: sources/bpf-next/net/atm/Makefile

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/atm/Makefile`
Purpose: build wiring for the ATM subtree.

Important symbols/configuration:
- Core ATM aggregate object `atm.o` is composed from `addr.o pvc.o signaling.o svc.o ioctl.o common.o atm_misc.o raw.o resources.o atm_sysfs.o`, plus `proc.o` under `CONFIG_PROC_FS`.
- `br2684.o` is built under `CONFIG_ATM_BR2684`.
- `pppoatm.o` under `CONFIG_PPPOATM`.

Dependencies/integration:
- Ties `CONFIG_ATM` and related options to compiled objects.

Risks:
- None; key value is seeing `atm_sysfs.o` as part of core ATM and `br2684.o` as optional.

Study notes:
- `atm.o` is a linked aggregate; these individual sources are not standalone modules.
