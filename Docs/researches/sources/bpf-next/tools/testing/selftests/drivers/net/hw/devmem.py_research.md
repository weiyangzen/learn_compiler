# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/devmem.py

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/devmem.py`
Purpose: exercise the generated `ncdevmem` helper for RX, TX, chunked TX, and HDS receive across a range of payload sizes. Important symbols are cached capability probe `require_devmem()`, disruptive tests `check_rx`/`check_tx`/`check_tx_chunks`, and `check_rx_hds()` which loops from 1 byte to 8192 bytes. Risk/study note: it relies on `socat`, random ports, remote execution, and a disruptive decorator because it directly drives data paths.
