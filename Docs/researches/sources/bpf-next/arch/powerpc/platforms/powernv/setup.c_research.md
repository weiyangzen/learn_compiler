# Research: sources/bpf-next/arch/powerpc/platforms/powernv/setup.c

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/setup.c`
Purpose: core PowerNV machine setup, especially firmware security feature parsing, early machine description population, IRQ controller selection, reboot/poweroff flows, and `define_machine(powernv)` registration. Important logic lives in `fw_feature_is()`, `init_fw_feat_flags()`, `pnv_setup_security_mitigations()`, `pnv_prepare_going_down()`, and the OPAL-backed restart/kexec helpers.

Dependencies/integration: heavily tied to OF `/ibm,opal`, OPAL firmware calls, XIVE/XICS, SMP init, and security mitigation plumbing like `setup_rfi_flush()`/`setup_entry_flush()`. Risks are firmware-contract sensitivity, long busy-loop retry paths in reboot/poweroff, and several behaviors that differ materially by CPU generation and MMU mode.
