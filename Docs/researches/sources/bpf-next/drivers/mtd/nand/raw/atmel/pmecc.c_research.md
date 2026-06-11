# Research: sources/bpf-next/drivers/mtd/nand/raw/atmel/pmecc.c

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/atmel/pmecc.c`
- Purpose: standalone Atmel PMECC engine driver plus reusable ECC helper library for NAND controller users.
- Important symbols: `struct atmel_pmecc` owns registers/caps/lock; `struct atmel_pmecc_user` caches chosen configuration and allocates BCH scratch arrays; `struct atmel_pmecc_caps` describes SoC-specific strength tables, error-location register layout, and behavior flags.
- ECC algorithm split: hardware computes syndromes/remainders and error locations, while software builds Galois-field tables, computes full syndromes (`atmel_pmecc_substitute()`), derives sigma polynomials (`atmel_pmecc_get_sigma()`), and flips data/ECC bits in `atmel_pmecc_correct_sector()`.
- Configuration path: `atmel_pmecc_prepare_user_req()` validates requested page/OOB/ECC geometry and picks the strongest supported ECC that fits; `atmel_pmecc_create_user()` lays out all scratch buffers in one devm allocation and precomputes register cache values.
- Runtime API: exported helpers include `devm_atmel_pmecc_get()`, `atmel_pmecc_enable()/disable()`, `atmel_pmecc_wait_rdy()`, `atmel_pmecc_get_generated_eccbytes()`, and `atmel_pmecc_correct_erased_chunks()`.
- Dependencies: MMIO polling, platform resources, DT phandles/legacy fallbacks, NAND core enums, and the paired controller driver that feeds page/OOB data.
- Integration role: can be a separate DT-described ECC engine (`ecc-engine` phandle) or be instantiated from legacy NAND resources embedded in the consuming platform device.
- Risks/study notes: correctness depends on careful GF-table generation and sigma/error-location math; `atmel_pmecc_wait_rdy()` serializes engine use via a mutex begun in `enable()` and released in `disable()`, so callers must keep those paired; legacy fallback hardcodes resource indices.
