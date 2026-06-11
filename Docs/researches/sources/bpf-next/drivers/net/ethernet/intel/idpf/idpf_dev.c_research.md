# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_dev.c

Source group: `group-002509-562b0596b642`
Grouped report: `Docs/researches/groups/group-002509-562b0596b642_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_dev.c`
- Purpose: PF-specific device-ops and register-layout initialization for IDPF.
- Important symbols: `idpf_ctlq_reg_init()` fills mailbox queue register offsets, `idpf_mb_intr_reg_init()` and `idpf_intr_reg_init()` populate interrupt register mappings, `idpf_reset_reg_init()` and `idpf_trigger_reset()` handle reset plumbing, and `idpf_dev_ops_init()` wires the PF `dev_ops` table plus static MMIO regions.
- Dependencies: depends on PF register definitions from `idpf_lan_pf_regs.h`, control-queue types, interrupt/vector metadata, PTP structures, and IDC helpers.
- Integration role: this file binds generic driver logic from `idpf.h`/controlq code to actual PF hardware register addresses and PF-only behaviors such as PF reset and IDC registration.
- Risks: register offsets are translated through CP-provided capability data and MMIO region mapping; wrong region metadata propagates into bad MMIO access. `idpf_intr_reg_init()` allocates a temporary vector-reg array sized by reserved vectors and assumes `idpf_get_reg_intr_vecs()` returns enough entries.
- Study notes: this is the hardware adaptation layer for PF mode. Compare it with any VF-specific device-ops file to see what changes between PF and VF register models.
