# Research: sources/cmake/Utilities/cmcurl/lib/mqtt.c

## Purpose
Implements curl's MQTT and MQTTS protocol handlers. It builds CONNECT/SUBSCRIBE/PUBLISH/DISCONNECT frames, tracks MQTT protocol state per connection/easy handle, and drives the protocol through curl's generic multi-state callbacks.

## Important APIs/Data Structures
- `enum mqttstate`: protocol receive state machine with `MQTT_FIRST`, remaining-length decoding, `MQTT_CONNACK`, `MQTT_SUBACK`, and publish-wait/read states.
- `struct mqtt_conn`: connection-scoped state with `state`, `nextstate`, and `packetid`.
- `struct MQTT`: easy-scoped buffers and timing state, including `sendbuf`, `recvbuf`, `remaining_length`, `pkt_hd`, `lastTime`, and `pingsent`.
- `mqtt_setup_conn()`: allocates and installs MQTT metadata on the connection and easy handle.
- `mqtt_do()` / `mqtt_doing()` / `mqtt_done()`: main protocol hooks used by curl's transfer engine.
- `Curl_protocol_mqtt` and `Curl_protocol_mqtts`: exported protocol vtables registered through `mqtt.h`.

## Control Flow
- Setup starts in `mqtt_setup_conn()`, which allocates connection metadata and easy metadata and binds destructors through curl's meta store.
- `mqtt_do()` initializes ping timing, sends an MQTT CONNECT packet via `mqtt_connect()`, and moves the protocol state to wait for `CONNACK`.
- `mqtt_doing()` is the core nonblocking loop. It first flushes partial outgoing data from `sendbuf`, optionally sends keepalive PINGREQs, then consumes incoming bytes according to `struct mqtt_conn.state`.
- In `MQTT_FIRST` and `MQTT_REMAINING_LENGTH`, the code reads the fixed header and variable-length remaining-length field, then dispatches to `MQTT_CONNACK`, `MQTT_SUBACK`, or publish handling based on `nextstate` and the first byte.
- `mqtt_verify_connack()` validates the broker handshake. POST requests publish once and then send DISCONNECT; non-POST requests send SUBSCRIBE and transition into SUBACK/publish wait states.
- `mqtt_read_publish()` handles SUBACK completion and streaming of incoming PUBLISH payload data to `Curl_client_write()`. It loops between `MQTT_PUBWAIT` and `MQTT_PUB_REMAIN` until the broker disconnects or the transfer ends.

## Dependencies
- Uses curl core transfer APIs: `Curl_xfer_send`, `Curl_xfer_recv`, `Curl_client_write`, `Curl_pgrs_now`, `Curl_pgrsSetDownloadSize`, and `Curl_debug`.
- Relies on curl metadata storage via `Curl_meta_set/get` and `Curl_conn_meta_set/get` for per-easy and per-connection state.
- Depends on `curlx_dynbuf` for incremental buffering and on URL helpers such as `Curl_urldecode`.
- MQTTS adds `mqtts_connecting()`, which delegates TLS establishment to `Curl_conn_connect()`.

## Integration Points
- Exported through `mqtt.h` as `Curl_protocol_mqtt` and, under `USE_SSL`, `Curl_protocol_mqtts`.
- The protocol vtables plug into `multi.c` through the generic `do_it`, `doing`, `connecting`, and pollset callback slots.
- `mqtt_pollset()` tells the multi layer to wait for readability on the first socket during DOING/PROTOCONNECT processing.
- Uses curl's request fields (`data->state.aptr.user/passwd`, `data->set.postfields`, `data->state.up.path`, `data->set.upkeep_interval_ms`) as the source of MQTT credentials, topic, payload, and keepalive policy.

## Risks
- MQTT frame parsing is byte-oriented and stateful; a bad state transition or incorrect `remaining_length` decode leads to `CURLE_WEIRD_SERVER_REPLY` or desynchronization.
- Partial writes are buffered in `sendbuf`; if callers misuse lifecycle hooks, buffered outgoing data could be dropped or retried incorrectly.
- Client ID generation assumes exactly `MQTT_CLIENTID_LEN` bytes after random fill; any future length change requires coordinated updates.
- Publish reads stream raw payload bytes without MQTT QoS handling beyond the current minimal assumptions, so higher QoS broker behavior is not implemented here.
- Keepalive handling only tracks a single outstanding ping and treats EOF during receive paths as transfer failure.

## Test/Build Signals
- Entire file is excluded by `#ifndef CURL_DISABLE_MQTT`; `Curl_protocol_mqtts` is additionally gated by `#ifdef USE_SSL`.
- Debug builds expose MQTT state transitions through `statenames[]` and `infof()` traces.
- There are no in-file `@unittest` markers in this source, so validation appears to rely on higher-level protocol tests and runtime tracing rather than local unit hooks.
