# Research: sources/bpf-next/drivers/crypto/hisilicon/trng/trng.c

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/trng/trng.c`
Purpose: platform driver for HiSilicon TRNG hardware, exposing both `hwrng` and, on newer hardware, a crypto RNG (`stdrng`) backed by a software DRBG seeded from the hardware TRNG block.

Important symbols/configuration: `struct hisi_trng` holds MMIO base, version, DRBG state, and list membership; `hisi_trng_alg` registers the crypto RNG; `hisi_trng_read()` services raw hwrng reads; `hisi_trng_set_seed()`, `hisi_trng_reseed()`, `hisi_trng_get_bytes()`, and `hisi_trng_generate()` implement the DRBG path. `HISI_TRNG_VER_V1` disables crypto RNG registration for v1.

Dependencies: platform bus, ACPI matching, `hwrng`, crypto RNG core, MMIO polling helpers, and a global device list protected by `trng_devices.lock`.

Integration role: unlike SEC/ZIP, this is not QM-based. It provides entropy directly to the kernel hwrng framework and optionally to the crypto API as `"stdrng"`.

Risks: the remove path busy-waits in `while (hisi_trng_del_from_list(trng)) ;`, so lingering users can spin CPU. Device selection for crypto contexts is simple least-`ctx_num` balancing across a global list. DRBG reseeding policy is based on `random_bytes` accounting and hardware reads, so failures in raw TRNG reads propagate into generate requests.

Study notes: separate the two service surfaces. `hisi_trng_read()` is raw hardware entropy; `hisi_trng_generate()` is DRBG output with reseed logic. Probe registers both when supported, but the crypto RNG is reference-counted globally with `trng_active_devs`.
