# Research: sources/bpf-next/drivers/char/hw_random/optee-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/optee-rng.c`
TEE-backed hwrng client that opens an OP-TEE session to a Trusted Application, allocates shared memory on init, and services reads by invoking `TA_CMD_GET_ENTROPY` into that shared buffer. Important configuration comes from `TA_CMD_GET_RNG_INFO`, which fills `data_rate` and `quality`, and from the `tee_client_device_id` UUID that binds the driver to the trusted app. Risks/study notes: `pvt_data` is a single global instance, so the implementation is effectively singleton and not obviously multi-device-safe; the blocking read loop only retries a very small number of times (`timeout` starts at 1), so “wait” does not mean “keep retrying until full”.
