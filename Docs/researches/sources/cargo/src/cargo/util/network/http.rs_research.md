# Research: sources/cargo/src/cargo/util/network/http.rs

## Purpose
This module configures libcurl HTTP handles for Cargo, translating Cargo config and environment into a reusable blocking or async-compatible transport configuration.

## Important APIs/Data Structures
- `http_handle` and `http_handle_and_timeout` build preconfigured `curl::easy::Easy` handles.
- `needs_custom_http_transport` decides whether Cargo's custom transport stack is needed.
- `HandleConfiguration` stores proxy, CA, SSL, timeout, debug, and multiplexing settings and can configure both `Easy` and `Easy2`.
- `HttpTimeout { dur, low_speed_limit }` stores connection and low-speed timeout policy.

## Control Flow
- `HandleConfiguration::new` first rejects all HTTP access when Cargo is in offline mode.
- It loads HTTP config, proxy settings, certificate paths, revocation policy, TLS version constraints, debug settings, and HTTP/2 multiplexing preference from `GlobalContext`.
- Windows gets a default max TLS version clamp to 1.2 as a compatibility workaround unless the user configured a version explicitly.
- `configure`/`configure2` apply the stored settings to curl handles and enable HTTP/2 plus `pipewait` through the macros in `network/mod.rs`.
- `debug` sanitizes sensitive headers before emitting verbose transport traces.
- `HttpTimeout::configure` and `configure2` convert Cargo's timeout policy into curl connect/low-speed settings.

## Dependencies
- Uses `curl`, `tracing`, `GlobalContext`, `CargoResult`, and `crate::util::context::{SslVersionConfig, SslVersionConfigRange}`.
- Consults `network/proxy.rs` for proxy discovery.

## Integration Points
- `http_async.rs` reuses `HandleConfiguration` and `HttpTimeout` for the async worker transport.
- `errors.rs` can render unsuccessful HTTP responses built from handles configured here.
- `needs_custom_http_transport` is an upstream decision point for choosing Cargo's custom HTTP implementation.

## Risks
- Platform-specific TLS behavior, especially the Windows 1.3 clamp, can alter connectivity in subtle ways.
- Debug logging must continue to redact auth and cookie data correctly.
- The custom transport path is explicitly noted as less battle-tested than the default path.

## Test/Build Signals
This file has no local tests. Its main signals are compile-time compatibility with curl features and successful integration with the async HTTP client and network retry logic.
