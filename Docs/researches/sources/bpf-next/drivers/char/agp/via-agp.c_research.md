# Research: sources/bpf-next/drivers/char/agp/via-agp.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/agp/via-agp.c`
- Purpose: VIA AGPGART host-bridge driver supporting both classic and AGP3-era VIA chipsets.
- Important symbols: AGP2 path `via_fetch_size()`, `via_configure()`, `via_tlbflush()` and `via_driver`; AGP3 path `via_fetch_size_agp3()`, `via_configure_agp3()`, `via_tlbflush_agp3()` and `via_agp3_driver`; chipset/version selector `check_via_agp3()`.
- Dependencies: generic AGP backend, PCI config registers, `get_agp_version()` from generic code, and a large static PCI ID/name table.
- Integration role: thin register-programming layer that selects either old VIA aperture register semantics or newer AGP3 register block semantics before handing off to generic GATT/memory helpers.
- Risks: `via_agp3_driver.size_type` is set to `U8_APER_SIZE` while `via_fetch_size_agp3()` uses `A_SIZE_16(...)`, which looks inconsistent in the visible code; AGP3 detection depends on `VIA_AGPSEL` compatibility-mode bit and chipset quirks.
- Study notes: the main thing to verify when studying behavior is which driver table ends up installed after `check_via_agp3()`.
