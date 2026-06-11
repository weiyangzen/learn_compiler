# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_acl.h

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_acl.h`
- Purpose: public ACL match/action schema and API for the Prestera ACL subsystem.
- Important symbols: match types in `enum prestera_acl_match_type`, action IDs in `enum prestera_acl_rule_action`, `PRESTERA_ACL_PCL_ID_MAKE`, `struct prestera_acl_match`, `prestera_acl_rule_entry_key`, `prestera_acl_rule_entry_arg`, `prestera_acl_rule`.
- Dependencies: counter subsystem for action counting and general kernel types.
- Integration role: defines the data passed from higher-level flow parsing code into the ACL engine and ultimately to hardware rule programming.
- Risks: flat `rule_match_set*` macros write raw words into protocol-independent match arrays; callers must supply correct endian/field packing.
- Study notes: the PCL ID macros are central because rulesets encode user ID plus chain ID into one match field.
