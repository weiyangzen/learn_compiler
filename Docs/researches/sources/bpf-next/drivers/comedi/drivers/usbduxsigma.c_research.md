# Research: sources/bpf-next/drivers/comedi/drivers/usbduxsigma.c

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/comedi/drivers/usbduxsigma.c`
Comedi USB driver for USB-DUX-SIGMA, supporting 24-bit AI, 8-bit AO, 24-bit DIO, and optional PWM on high-speed links. Core symbols are `struct usbduxsigma_private`, the AI/AO URB pipelines, `usbduxsigma_chans_to_interval()` for scan timing, `create_adc_command()` for mux masks, and the various command IDs such as `USBBUXSIGMA_AD_CMD`; it depends on Comedi USB, unaligned/big-endian helpers, firmware loading, and USB isoch/bulk APIs. Integration-wise `usbduxsigma_auto_attach()` selects altsetting 3, loads firmware, allocates 3 or 4 subdevices, and runs `usbduxsigma_getstatusinfo()` as a startup health check. Risks/study notes: AI data mixes a DIO byte with big-endian 24-bit samples, some AO packing is byte-oriented and hardware-specific, and `usbduxsigma_ao_cmdtest()` contains an apparent stray `mutex_unlock(&devpriv->mut)` on error without a matching lock in that function, which is worth follow-up.
