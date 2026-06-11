# Research: sources/bpf-next/drivers/input/touchscreen/pcap_ts.c

Source group: `group-002035-f7e73b7adfaf`
Grouped report: `Docs/researches/groups/group-002035-f7e73b7adfaf_research.md`

## `sources/bpf-next/drivers/input/touchscreen/pcap_ts.c`
Purpose: Motorola PCAP2 touchscreen driver using the PMIC ADC and a delayed-work polling state machine after an initial touch IRQ. Important symbols/config: `read_state` cycles through `PRESSURE`, `XY`, `STANDBY`, `NONTS`; `pcap_ts_event_touch()` kicks sampling when the touch IRQ fires; `pcap_ts_work()` sets TS mode bits and starts async ADC conversion; callback `pcap_ts_read_xy()` alternates pressure and XY reads, reports touches, and self-reschedules every `SAMPLE_DELAY`. Dependencies/integration: EZX PCAP MFD APIs (`pcap_set_ts_bits`, `pcap_adc_async`, `pcap_to_irq`), platform driver, and input open/close to manage ADC mode. Risks/study notes: pressure is explicitly marked unreliable; release is inferred from X/Y bounds, not a dedicated pen-up flag; manual allocation/request_irq error paths are older-style and worth checking if modifying.
