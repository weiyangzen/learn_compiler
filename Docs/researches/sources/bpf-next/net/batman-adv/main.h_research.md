# Research: sources/bpf-next/net/batman-adv/main.h

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/main.h`
- Purpose: central constants, mesh/global enums, protocol timing/size tunables, and common inline utilities shared across batman-adv.
- Important symbols/config: version strings, protocol constants like `BATADV_TTL`, `BATADV_TQ_LOCAL_WINDOW_SIZE`, BLA/DAT/fragmentation timeouts and limits, mesh/gateway uevent enums, helper macros `batadv_seq_before/after`, `batadv_atomic_dec_not_zero`, per-cpu counter helpers, `BATADV_SKB_CB`, and inline helpers `batadv_print_vid`, `batadv_compare_eth`, `batadv_has_timed_out`.
- Dependencies/integration: nearly every file in the subset includes this; it is the configuration hub controlling behavior across OGM windows, MTU/fragmentation limits, BLA timing, DAT timeouts, and receive-path conventions.
- Risks/study notes: changing these constants has wide cross-subsystem impact; `BATADV_EXPECTED_SEQNO_RANGE` and sequence helpers encode wraparound assumptions; the self-include `#include "main.h"` near the bottom is harmless because of include guards but is unusual and worth noting during cleanup reviews.
