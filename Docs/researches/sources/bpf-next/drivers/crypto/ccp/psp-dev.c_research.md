# Research: sources/bpf-next/drivers/crypto/ccp/psp-dev.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/psp-dev.c`
- Purpose: main PSP subdevice lifecycle and mailbox plumbing. It allocates `struct psp_device`, reads capability bits, wires interrupts, initializes subfeatures (SEV, TEE, SFS, platform access, DBC, HSTI), and exposes master-device lookup.
- Important symbols: `psp_mailbox_command()` is the base mailbox submission routine; `psp_extended_mailbox_cmd()` wraps extended commands; `psp_get_capability()` seeds `capability.raw`; `psp_init()` orders subdevice initialization; `psp_dev_init()`/`psp_dev_destroy()` manage lifecycle.
- Dependencies/integration: depends on `sp_device` hooks for master selection and IRQ registration, hardware register offsets from `psp_vdata`, and submodules `sev`, `tee`, `sfs`, `platform-access`, `dbc`, `hsti`.
- Risks: init ordering matters, especially platform access before DBC and HSTI after platform access. On failure, some unwind paths are shallow; the caller relies on subdevice init functions to keep partial state safe.
- Study notes: this is the PSP hub. Follow `psp_dev_init()` to understand which features are optional, capability-gated, or register-layout-gated.
