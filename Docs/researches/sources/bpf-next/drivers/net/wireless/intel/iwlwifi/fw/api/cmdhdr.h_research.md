# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/cmdhdr.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/cmdhdr.h`
Defines the generic host-command wire framing: queue/index extraction macros (`SEQ_TO_QUEUE`, `SEQ_TO_INDEX`), short vs wide command headers, command-ID encoding helpers, and generic payload wrappers like `iwl_cmd_response`. This is foundational plumbing used across TX reclaim, transport sequencing, and grouped command construction. Risks are low-level but critical: the queue/index bit layout is hard-coded into many callers, and any header-width/group mismatch breaks command parsing globally.
