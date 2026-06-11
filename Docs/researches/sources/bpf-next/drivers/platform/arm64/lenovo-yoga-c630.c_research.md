# Research: sources/bpf-next/drivers/platform/arm64/lenovo-yoga-c630.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/arm64/lenovo-yoga-c630.c`
Lenovo Yoga C630 EC core transport: it serializes SMBus block requests under a mutex, exports simple read/read16/UCSI helpers plus an event notifier chain, and creates auxiliary devices for PSY and UCSI consumers. Important symbols are `yoga_c630_ec_request()`, exported `yoga_c630_ec_*` helpers, `yoga_c630_ec_thread_intr()`, and `yoga_c630_aux_init()`. It depends on I2C, auxiliary bus, and a platform-data header for the shared UCSI/PSY ABI. Study note: this file is intentionally thin; most device functionality is expected to live in the auxiliary subdrivers.
