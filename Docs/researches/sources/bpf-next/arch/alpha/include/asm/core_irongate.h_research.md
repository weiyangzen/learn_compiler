# Research: sources/bpf-next/arch/alpha/include/asm/core_irongate.h

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/include/asm/core_irongate.h`
- Purpose: Alpha IRONGATE (AMD-751/761) chipset register map and I/O access model.
- Important symbols/config: `Irongate0`/`Irongate1` CSR structs, memory-space bases (`IRONGATE_MEM/IO/CONF`), `IGCSR()` config-space addressing, machine-check frame `el_IRONGATE_sysdata_mcheck`, inline `irongate_*` mapping helpers.
- Dependencies: Alpha address constants and `asm/io_trivial.h`; optional `USE_48_BIT_KSEG`.
- Integration role: provides platform definitions and MMIO/PIO mapping semantics for Nautilus/Irongate-based Alpha systems, parallel to `core_cia.h` for a different chipset family.
- Risks: CSR struct layout is hardware ABI; config-space addressing macro encodes bus/device/function/register directly into physical address space. `irongate_is_mmio()` boundary logic is address-range sensitive.
- Study notes: unlike CIA’s sparse-space complexity, Irongate uses linear accesses; comparing these two headers shows how much chipset choice shapes Alpha’s low-level I/O model.
