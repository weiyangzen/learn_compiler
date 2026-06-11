# Research: sources/bpf-next/drivers/firmware/efi/libstub/random.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/random.c`
- Purpose: obtain random bytes from EFI RNG and construct/publish a persistent Linux EFI random-seed config table.
- Important symbols/config: local `efi_rng_protocol_t`, `efi_get_random_bytes()`, `efi_random_get_seed()`.
- Dependencies: RNG protocol, EFI variable services (`RandomSeed`), config-table lookup/install, memory wiping helpers.
- Integration role: feeds kernel entropy initialization and supports seed chaining from prior boot stages or EFI variables.
- Risks/study notes: concatenates current RNG output, nonvolatile variable seed, and prior config-table seed; aggressively wipes buffers on failure/supersession; handles raw-algorithm unsupported by falling back to any available RNG.
