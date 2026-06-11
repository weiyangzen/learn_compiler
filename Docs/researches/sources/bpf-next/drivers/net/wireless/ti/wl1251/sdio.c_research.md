# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/sdio.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/sdio.c`
- Purpose: SDIO transport binding for wl1251, including raw data IO, ELP byte accesses, IRQ plumbing, runtime PM power control, and probe/remove.
- Important symbols/config: `wl1251_sdio_ops` supplies the transport vtable; `wl1251_sdio_read_elp()` uses `sdio_writeb_readb()` because plain CMD52 reads are unsuitable for RAW access; probe chooses either dedicated out-of-band IRQ or SDIO IRQ and honors DT property `ti,wl1251-has-eeprom`.
- Dependencies/integration: depends on `wl1251_alloc_hw()`, `wl1251_init_ieee80211()`, and the generic transport contract in `struct wl1251_if_operations`.
- Risks/study notes: `wl1251_sdio_ops` is a writable static object and probe mutates its `enable_irq`/`disable_irq` function pointers globally, so multiple devices with different IRQ modes would share last-writer-wins behavior. Remove unconditionally calls `sdio_release_irq()` even when a dedicated GPIO/line IRQ was used.
