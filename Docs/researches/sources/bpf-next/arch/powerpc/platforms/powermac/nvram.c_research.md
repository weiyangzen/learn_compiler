# Research: sources/bpf-next/arch/powerpc/platforms/powermac/nvram.c

Source group: `group-000845-33aa4380c44b`
Grouped report: `Docs/researches/groups/group-000845-33aa4380c44b_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/nvram.c`
- Purpose: PowerMac NVRAM backend selection and access, including Core99 flash-backed banked NVRAM, direct/indirect MMIO NVRAM, and PMU-mediated fallback on PPC32.
- Important symbols/config: `NVRAM_SIZE`, CHRP/Core99 header structs, `core99_nvram_*` read/write/size/sync helpers, bank-specific flash ops (`sm_*`, `amd_*`), `lookup_partitions()`, `pmac_nvram_init()`, and exported XPRAM helpers.
- Dependencies: `ppc_md` machine descriptor hooks are filled here (`nvram_read_val`, `nvram_write_val`, `nvram_sync`, `machine_shutdown`), plus OF resource lookup, PMU commands, memblock allocation, MMIO, and partition parsing based on CHRP headers.
- Integration role: setup calls `pmac_nvram_init()` during arch setup. On Core99, the code mirrors active bank contents into RAM, updates checksums/generation on sync, flips banks, erases/writes flash, and exposes partition offsets for OF/XPRAM/NR consumers.
- Risks: flash programming is fully hand-rolled with busy-wait timeouts and post-write memcmp verification. There is a likely bank-selection bug pattern in `sm_*`/`amd_*`: they compute `base` from `core99_bank` instead of the `bank` argument, which matters because `core99_nvram_sync()` flips `core99_bank` before calling them. Partition scanning trusts on-media headers and steps by `hdr->len * 0x10`.
- Study notes: separate “logical API in RAM” from “physical flash sync.” The Core99 path is safest to study via `core99_nvram_setup()` then `core99_nvram_sync()`. For classic machines, the direct/indirect/PMU cases are thin wrappers around `ppc_md`.
