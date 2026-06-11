# Research: sources/bpf-next/drivers/crypto/qcom-rng.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qcom-rng.c`
- Purpose: Qualcomm PRNG/TRNG platform driver exposing both crypto RNG and optional hwrng interfaces.
- Important symbols/configuration: PRNG register offsets/masks, `qcom_rng_match_data` feature knobs (`skip_init`, `hwrng_support`), `qcom_rng_read()` polling loop, and algorithm registration `qcom_rng_alg`.
- Dependencies: crypto RNG API, hwrng framework, clocks, OF/ACPI match data, MMIO polling.
- Integration role: probe registers a single global `qcom_rng_dev` used by transform init; specific compatibles decide whether hardware needs initialization and whether `/dev/hwrng` support is exposed.
- Risks/study notes: global singleton `qcom_rng_dev` means multiple devices are not modeled independently; `qcom_rng_read()` treats a zero data word as `-EINVAL`, which is a policy decision visible in entropy delivery.
