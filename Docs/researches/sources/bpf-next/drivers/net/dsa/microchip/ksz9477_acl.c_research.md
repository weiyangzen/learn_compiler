# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz9477_acl.c

Source group: `group-002367-efcf75f75c42`
Grouped report: `Docs/researches/groups/group-002367-efcf75f75c42_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz9477_acl.c`
Purpose: implements the KSZ9477 per-port ACL software model and hardware programming path, including rule construction, block movement/sorting, enable/disable, and writeback to the switch ACL table.

Important symbols/configuration:
- ACL byte layout is modeled explicitly through `enum ksz9477_acl_port_access` and register-field macros for mode (`KSZ9477_ACL_MD_*`), enable (`KSZ9477_ACL_ENB_*`), source/destination, equality, and action priority mode.
- `ksz9477_acl_set_reg()` is the core serializer: it writes a logical ACL byte and updates byte-enable bytes at offsets `0x10/0x11`.
- Rule validity and block structure are enforced by `ksz9477_acl_is_valid_matching_rule()` and `ksz9477_acl_get_cont_entr()`, which interpret RuleSet linkage (`entry[E]/entry[F]`) as a contiguous block contract.
- Reordering is handled by `ksz9477_acl_update_linkage()`, `ksz9477_acl_move_entries_*()`, `ksz9477_acl_move_entries()`, `ksz9477_swap_acl_blocks()`, and `ksz9477_sort_acl_entries()`.
- Hardware sync path is `ksz9477_acl_wait_ready()` -> `ksz9477_acl_entry_write()` -> `ksz9477_acl_write_list()`.
- Port control is toggled by `ksz9477_acl_port_enable()` / `ksz9477_acl_port_disable()`.
- Current rule-building support is L2-focused via `ksz9477_acl_matching_rule_cfg_l2()`, `ksz9477_acl_action_rule_cfg()`, `ksz9477_acl_processing_rule_set_action()`, and `ksz9477_acl_match_process_l2()`.

Dependencies:
- `ksz9477.h` for ACL structs/prototypes, `ksz9477_reg.h` for port ACL/prio/auth registers, and `ksz_common.h` for per-port I/O helpers and device layout.
- Uses kernel bitops/field macros and dev logging heavily.

Integration role:
- This file provides the in-memory ACL table that TC flower code edits before writing to hardware.
- `ksz9477_port_setup()` in the main driver initializes per-port ACL state through `ksz9477_port_acl_init()`, so ACL hardware is explicitly zeroed and made predictable during port bring-up.

Risks:
- Complex-rule support assumes contiguous linked entries only; fragmented RuleSets are rejected.
- Sorting is effectively block-based bubble sort on the software cache, so correctness depends on linkage metadata staying internally consistent.
- Removal/writeback uses sentinel byte-enable values (`0xff`) to force zeroing stale hardware entries; that is subtle and easy to break if entry layout rules change.
- No visible locking protects ACL cache mutation here; safety depends on higher-level serialization from callers.
- `ksz9477_acl_write_list()` mixes “active count” semantics with raw entry byte-enable state, so partially initialized cache entries would be dangerous.

Study notes:
- The most important concept is that one logical ACL rule may span multiple hardware entries, with the first entry acting as the processing/action anchor and RuleSet bitmap owner.
- Follow the software lifecycle: init empty cache -> add match entries -> attach action on first entry -> sort by priority -> write all entries to hardware.
- The comments are unusually detailed and largely define the hardware ABI for ACL bytes.
