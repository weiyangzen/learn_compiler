# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/chan.h

Source group: `group-002889-6ab52ce2dbde`
Grouped report: `Docs/researches/groups/group-002889-6ab52ce2dbde_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/chan.h`
- Purpose: declares the public interface and policy constants for channel-context and MCC handling, plus lightweight inline accessors for entity state/mode.
- Important symbols/configuration: defines the MCC timing policy constants (`RTW89_MCC_*`), courtesy thresholds, role counts, and enums describing multi-role classification (`rtw89_mr_wtype`, `rtw89_mr_wmode`, `rtw89_mr_ctxtype`). `struct rtw89_chanctx_pause_parm`, `struct rtw89_chanctx_cb_parm`, and `struct rtw89_entity_weight` are the main coordination structs. `rtw89_mgnt_chan_get()` wraps `__rtw89_mgnt_chan_get()` for management-channel lookup.
- Dependencies: includes `core.h` for all referenced driver types and enums. The inline accessors use `READ_ONCE`/`WRITE_ONCE`, so callers can cheaply read/update shared channel-entity state without open-coding memory-order conventions.
- Integration role: this header is the API surface used by the rest of the driver to create channels, recalc entity mode, queue chanctx work, pause/proceed MCC, query multi-role context summaries, and hook mac80211 chanctx operations.
- Risks: many constants here are policy, not hardware fact; changing them alters scheduler behavior globally. The courtesy macro `RTW89_MCC_REQ_COURTESY()` assumes `tob_*`/`toa_*` fields are meaningful signed quantities from the pattern calculator, so changes to those field types or semantics would ripple into MCC scheduling.
- Study notes: the header cleanly separates three concepts that are easy to mix up in the `.c` file: entity mode/state, chanctx pause/proceed control, and MCC-specific scheduling metadata. Keep those categories distinct when reading callers.
