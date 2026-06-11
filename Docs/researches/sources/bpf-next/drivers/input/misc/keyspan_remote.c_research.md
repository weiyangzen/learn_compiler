# Research: sources/bpf-next/drivers/input/misc/keyspan_remote.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/keyspan_remote.c`
- Purpose: USB input driver for the Keyspan DMR remote, decoding a custom bitstream carried in 8-byte interrupt packets into button press/release events.
- Important symbols/config: Vendor/product IDs for UIA11, bit-pattern constants (`ZERO`, `ONE`, `SYNC`, `STOP`), static `keyspan_key_table[]`, parser state in `struct bit_tester`, and staged decode state (`remote->stage` 0/1/2). `keyspan_check_data()` implements the parser.
- Dependencies: USB core/input glue (`usb/input.h`), coherent URB buffer handling, interrupt IN endpoint discovery, input key reporting with MSC scan codes.
- Integration role: `probe()` allocates USB/input objects, sends three vendor control messages in `keyspan_setup()`, builds the keymap and URB, and registers the input device. Runtime is interrupt-driven: `keyspan_irq_recv()` resubmits the URB continuously and feeds data into the staged bitstream decoder.
- Risks: Parser robustness depends on packet ordering and repeated-message behavior; several `keyspan_load_tester()` calls in stage 2 ignore error returns, so malformed/incomplete streams may continue with stale state. The toggle bit is used to suppress repeats, meaning lost packets can collapse state transitions rather than explicitly reporting errors.
- Study notes: The core logic is not USB-specific; it is essentially a finite-state decoder over pulse-coded bits. Understand stage 0/1/2 first, then the rest of the driver is straightforward USB input plumbing.
