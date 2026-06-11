# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/rfkill.h

Source group: `group-002854-096001ce2f86`
Grouped report: `Docs/researches/groups/group-002854-096001ce2f86_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/rfkill.h`
Purpose: Small public interface for RTL8187 rfkill support.

Important symbols/configuration:
- Declares `rtl8187_rfkill_init()`, `rtl8187_rfkill_poll()`, and `rtl8187_rfkill_exit()`.

Dependencies/integration:
- Included by `dev.c` and implemented by `rfkill.c`.

Risks:
- None; purely declarative.

Study notes:
- Header is intentionally minimal because all rfkill state lives in `struct rtl8187_priv`.
