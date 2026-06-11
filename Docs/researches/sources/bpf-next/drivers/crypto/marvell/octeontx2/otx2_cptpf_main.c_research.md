# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf_main.c

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf_main.c`
Purpose: PF PCI driver entrypoint. It handles probe/remove, AF mailbox bring-up, SR-IOV lifecycle, VF/FLR interrupt setup, sysfs knobs, initial device capability discovery, engine-group initialization, and devlink registration.

Important symbols/configuration: driver names/PCI IDs, revision constants `CPT_UC_RID_*`, VF mailbox/FLR/ME interrupt enable-disable helpers, sysfs attrs `kvf_limits` and `sso_pf_func_ovrd`, `cptpf_device_init()`, `cptpf_sriov_enable()/disable()`, and `otx2_cptpf_probe()/remove()`.

Dependencies: firmware/sysfs core, hw-types header, common CPT helpers, devlink glue, ucode manager, CN10K LMTST support, RVU register macros.

Integration role: this is the PF control-plane root. It ensures the AF is reachable, sets up mailbox channels, initializes engine groups and inline-capable LFs, and exposes VFs plus management controls.

Risks: probe defers if AF is absent; partial SR-IOV enable must unwind mailbox, FLR workqueue, interrupts, and engine groups; `kvf_limits` sysfs directly controls VF LF allocation policy without additional synchronization here.

Study notes: follow resource ordering carefully: PCI enable -> MSIX -> AFPF mailbox -> ready handshake -> device init -> LMTST -> engine groups -> sysfs/devlink. That ordering explains later assumptions in VF/PF mailbox paths.
