# Research: sources/bpf-next/arch/s390/crypto/prng.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/crypto/prng.c`
- Purpose: exposes `/dev/prandom` backed by s390 hardware PRNG facilities, with selectable TDES or SHA-512 DRBG modes, optional TRNG-assisted seeding, sysfs controls, and FIPS self-tests.
- Important symbols: module params `mode`, `chunksize`, `reseed_limit`; workspace unions `prng_ws_s` and `prno_ws_s`; `generate_entropy()` mixes TOD-clock samples and `get_random_bytes()` then hashes via SHA-512; TDES path uses `cpacf_kmc(CPACF_KMC_PRNG)`; SHA-512 path selftests against fixed vectors, seeds with TRNG or synthesized entropy, and performs conditional continuous test in FIPS mode.
- Dependencies/integration: misc device registration, sysfs attributes, CPACF KMC/PRNO/TRNG, `get_random_bytes`, scheduler/signal handling, and FIPS state.
- Risks/study notes: SHA-512 mode is preferred when PRNO is available; TDES mode is compatibility. Error paths set `prng_errorflag`, causing later reads to fail with `-EPIPE`. Entropy-generation assumptions are explicitly heuristic, not formal entropy estimation.
