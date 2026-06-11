# Research: sources/bpf-next/drivers/net/dsa/bcm_sf2.h

Source group: `group-002365-8f2f2bff162d`
Grouped report: `Docs/researches/groups/group-002365-8f2f2bff162d_research.md`

## `sources/bpf-next/drivers/net/dsa/bcm_sf2.h`
- Purpose: private driver header defining SF2 state, low-level MMIO helpers, interrupt-mask helpers, and CFP function declarations.
- Important symbols/config:
  `struct bcm_sf2_priv` is the central state carrier.
  `struct bcm_sf2_hw_params`, `struct bcm_sf2_port_status`, and `struct bcm_sf2_cfp_priv` split hardware discovery, per-port state, and classifier bookkeeping.
  `SF2_IO_MACRO`, `SF2_IO64_MACRO`, and `SWITCH_INTR_L2` generate accessor/mask helpers.
- Dependencies: includes DSA, reset/clock/MMIO primitives, Broadcom `b53_priv.h`, and local register definitions in `bcm_sf2_regs.h`.
- Integration role: shared contract between the core driver and CFP implementation; also the place where 64-bit indirect register access is serialized via `indir_lock`.
- Risks:
  64-bit access depends on latched ancillary registers and the generated helpers; any bypass of these helpers can break atomicity.
  `port_sts` is sized to `DSA_MAX_PORTS`, so callers must respect detected `num_ports`.
- Study notes: read this before `bcm_sf2.c` and `bcm_sf2_cfp.c`; it explains most opaque fields and the register-access model.
