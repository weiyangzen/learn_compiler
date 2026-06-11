# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/spt.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/spt.c`
Purpose: Sunrise Point platform descriptor and compatibility shim for Coffee Lake systems that look like Kaby Lake CPUs but use Cannon Lake-style PCH behavior.

Important symbols/configuration:
- `spt_pll_map`, `spt_mphy_map`, `spt_pfear_map`, `spt_ltr_show_map`, `spt_reg_map`: older platform tables using direct XRAM PFEAR and MPHY/PLL support.
- `spt_pmc_pci_id[]`: PCI probe test for actual Sunrise Point PMC hardware.
- `spt_core_init()`: if SPT PCI ID is absent, falls back to `cnp_pmc_dev` regmap instead of `spt_reg_map`.

Dependencies:
- Uses PCI presence detection plus shared init from `generic_core_init()`.

Integration role:
- Selected for Skylake/Kaby Lake CPUs in `core.c`.
- Encodes the “CPU family does not uniquely determine PMC register model” quirk.

Risks:
- Runtime fallback means the same CPU-ID match can drive different regmaps based on PCI presence; this is correct but non-obvious.
- Older SPT path is the only one here exposing MPHY/PLL status through the XRAM messaging path.

Study notes:
- This is the main legacy branch before CNP/TGL-style LPM support appears.
- The Coffee Lake comment is important when reading CPU-ID dispatch in `core.c`.
