# Research: sources/bpf-next/drivers/input/misc/pcap_keys.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/pcap_keys.c`
- Purpose: Very small input driver for Motorola PCAP2 power-key and headphone-button events.
- Important symbols/config: `struct pcap_keys`, shared IRQ handler `pcap_keys_handler()`, and use of `PCAP_REG_PSTAT` plus interrupt-to-PCAP mapping helpers.
- Dependencies: EZX PCAP MFD APIs (`ezx_pcap_read`, `pcap_to_irq`, `irq_to_pcap`), platform driver, input core.
- Integration role: `probe()` allocates state and input device, exposes `KEY_POWER` and `KEY_HP`, registers the input device, and requests two IRQs. IRQ handler reads status, maps ONOFF or MIC sources to active-low key states, and syncs.
- Risks: Uses manual resource management and old-style request/free IRQ flow. No debounce or wake management is implemented here.
- Study notes: Essentially a two-key interrupt bridge from the PCAP PMIC into the input subsystem.
