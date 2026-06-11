# Research: sources/bpf-next/drivers/char/ipmi/ipmi_si_parisc.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_parisc.c`
- Purpose: PA-RISC platform hook that discovers a fixed KCS-style IPMI SI device from parisc hardware descriptors.
- Important symbols: `ipmi_parisc_probe()` constructs a stack `si_sm_io` with `ipmi_kcs_si_info`, `SI_DEVICETREE`, memory address space, 1-byte registers/spacing, no IRQ, then calls `ipmi_si_add_smi()`.
- Integration role: `ipmi_si_parisc_init()`/`shutdown()` wrap `register_parisc_driver()` and `unregister_parisc_driver()`; `ipmi_parisc_tbl` matches specific parisc IDs.
- Dependencies: parisc bus APIs, `ipmi_si.h`, and core SI registration/removal functions.
- Risks/study notes: this path hardcodes KCS, byte-wide MMIO, and polling-only behavior; there is no runtime property decoding beyond `dev->hpa.start`.
