# Research: sources/bpf-next/net/bluetooth/selftest.c

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/selftest.c`
Purpose: Bluetooth subsystem self-test entrypoint, with visible focus here on ECDH known-answer tests and debugfs result reporting.

Important symbols/configuration:
- Built conditionally with `CONFIG_BT_SELFTEST_ECDH`.
- Embedded test vectors: `priv_*`, `pub_*`, `dhkey_*`.
- `test_ecdh_sample()` validates computed shared secrets for both sides of sample exchanges.
- `test_ecdh()` allocates `ecdh-nist-p256` KPP transform, runs 3 samples, measures runtime, stores `"PASS"`/`"FAIL"` in `test_ecdh_buffer`, and exposes it via debugfs file `selftest_ecdh`.
- `run_selftest()` sequences ECDH test then `bt_selftest_smp()`.

Dependencies/integration:
- Depends on crypto KPP API plus local helpers `set_ecdh_privkey()` and `compute_ecdh_secret()`.
- Uses debugfs and Bluetooth logging.
- Init path differs depending on whether `CONFIG_BT` is built-in or modular.

Risks:
- Failures still create the debugfs file, so consumers must read its contents rather than assuming presence means success.
- The visible tests are static known-answer tests only; they validate correctness of helper wiring, not broad crypto behavior/performance envelopes.

Study notes:
- Sample 3 uses the same private/public key on both sides, which is a useful deterministic self-check.
- Timing is reported in microseconds (`ns >> 10`), mainly for operator visibility rather than benchmarking rigor.
