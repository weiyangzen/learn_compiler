# Research: sources/bpf-next/sound/pci/asihpi/hpimsginit.c

Source group: `group-004237-8299717f6dc6`
Grouped report: `Docs/researches/groups/group-004237-8299717f6dc6_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpimsginit.c`
- Purpose: canonical message/response initialization helpers for HPI protocol v0 and v1.
- Important symbols: `msg_size[]` / `res_size[]` tables from `HPI_MESSAGE_SIZE_BY_OBJECT` and `HPI_RESPONSE_SIZE_BY_OBJECT`; `hpi_init_message()`, `hpi_init_response()`, `hpi_init_message_response()`, plus v1 variants; `gwSSX2_bypass` flips request type to `HPI_TYPE_SSX2BYPASS_MESSAGE`.
- Dependencies/integration: uses `array_index_nospec()` to sanitize object indexes before table lookup; every caller in `hpifunc.c`, `hpimsgx.c`, and `hpioctl.c` relies on these helpers to zero the right amount of a union-style message/response buffer and set default error state.
- Risks: size correctness depends entirely on the per-object size tables; visible code never updates `gwSSX2_bypass`, so alternate request typing is latent state; `hpi_init_response()` only clears `sizeof(*phr)`, assuming that is always at least the effective response size.
- Study notes: this file is the protocol framing root; understanding its versioning and sizing behavior makes the rest of the HPI stack easier to read.
