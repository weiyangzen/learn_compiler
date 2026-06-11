# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-lmcx-defs.h

Source group: `group-000778-458c3acf7101`
Grouped report: `Docs/researches/groups/group-000778-458c3acf7101_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-lmcx-defs.h`
- Purpose: very large register-definition header for the LMC/DDR memory controller, covering initialization, timing, ECC, leveling, PLL/DLL tuning, on-die termination, scrambling, characterization, and per-family variations.
- Important symbols: hundreds of `CVMX_LMCX_*` CSR macros plus family-dispatching inline address helpers (`CVMX_LMCX_DUAL_MEMCFG`, `CVMX_LMCX_ECC_SYND`, `CVMX_LMCX_FADR`, `CVMX_LMCX_NXM`). Union families include core config/control (`cvmx_lmcx_config`, `control`, `ctl`, `ctl1`), timing (`timing_params0/1`, `slot_ctl*`), training (`read_level_*`, `rlevel_*`, `wlevel_*`), PLL/DLL (`pll_*`, `dll_*`), and ECC/error (`ecc_synd`, `int`, `fadr`).
- Dependencies: relies on `CVMX_ADD_IO_SEG`, OCTEON family identification (`cvmx_get_octeon_family`, `OCTEON_*`, `OCTEON_FAMILY_MASK`), and manual `__BIG_ENDIAN_BITFIELD` structs.
- Integration role: this is the hardware ABI surface for DRAM bring-up and runtime memory-controller management. Any serious OCTEON DDR init/training code will depend on these exact encodings.
- Risks: highest complexity in the group. Family-specific struct overlays and address formulas make misuse easy; many fields are timing-critical and undocumented here; some names encode DDR2/DDR3-era behavior directly, so portability is poor. The file is also hard to audit because functional groupings are interleaved with per-model overlays.
- Study notes: read it by subsystem, not linearly: 1. address-selection helpers, 2. base config/control, 3. PLL/DLL, 4. leveling/training, 5. ECC/error, 6. ODT/scramble/characterization. The family overlays are the key theme.
