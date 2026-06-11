# Research: sources/bpf-next/tools/testing/selftests/ublk/stripe.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/stripe.c`
Purpose: implements a striped target across multiple backing files, splitting logical requests into per-file `iovec` fragments and issuing multiple io_uring operations. Important symbols: `stripe_conf`, `stripe_array`, `calculate_stripe_array()`, `stripe_queue_tgt_rw_io()`, `handle_flush()`, and CLI parsing for `--chunk_size`. Dependencies/integration: uses `backing_file_tgt_init()` and the shared target interface; it is the multi-backend stress case in the suite. Risks/study notes: fragmentation math is central and byte/sector conversions are manual, so off-by-one or short-I/O handling is the main area to study.
