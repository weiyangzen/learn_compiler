# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dvb-usb.h

Source group: `group-002252-d77760225504`
Grouped report: `Docs/researches/groups/group-002252-d77760225504_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dvb-usb.h`
- Purpose: core public header for the legacy `dvb-usb` framework. It defines the device/adapter/stream object model, remote-control abstractions, firmware hooks, and generic USB-streaming configuration used by many drivers in this subset.
- Important symbols: `struct dvb_usb_device_properties`, `dvb_usb_adapter_properties`, `dvb_usb_adapter_fe_properties`, `usb_data_stream_properties`, `usb_data_stream`, `dvb_usb_device`, `dvb_usb_adapter`, `dvb_usb_fe_adapter`. These are the contract each driver fills in before calling `dvb_usb_device_init()`.
- Configuration/logging: `dprintk`, `debug_dump`, and `DVB_USB_LOG_PREFIX` drive per-driver logging; `CONFIG_DVB_USB_DEBUG` changes debug behavior at compile time. Capability flags such as `DVB_USB_ADAP_HAS_PID_FILTER`, `DVB_USB_ADAP_RECEIVES_204_BYTE_TS`, and `DVB_USB_IS_AN_I2C_ADAPTER` steer framework behavior.
- Dependencies: Linux USB/input/firmware/mutex APIs, rc-core, DVB frontend/demux/net headers, `dvb-pll.h`, and `dvb-usb-ids.h`.
- Integration role: drivers populate callbacks for power, firmware, I2C, streaming, frontend/tuner attach, MAC readout, and RC polling; the library owns lifetime, adapter setup, and URB transport.
- Risks: many callbacks are optional and loosely validated, so driver bugs can surface as null hooks or inconsistent capability declarations. Several structures expose fixed-size arrays (`MAX_NO_OF_FE_PER_ADAP`, `MAX_NO_OF_ADAPTER_PER_DEVICE`, `DVB_USB_ID_MAX_NUM`) that constrain extensibility.
