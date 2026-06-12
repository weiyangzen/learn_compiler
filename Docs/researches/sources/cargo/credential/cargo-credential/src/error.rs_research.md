# Research: sources/cargo/credential/cargo-credential/src/error.rs

## Purpose
Defines the serializable error type used in Cargo's credential-provider protocol. It distinguishes retryable provider-skip conditions from fatal provider failures.

## Important APIs/Data Structures
The central type is the `Error` enum with variants `UrlNotSupported`, `NotFound`, `OperationNotSupported`, `Other(Box<dyn StdError + Send + Sync>)`, and `Unknown`. Supporting machinery includes `StringTypedError` and the `error_serialize` module for serializing error chains.

## Control Flow
The file mainly provides conversions: from `String`, `&str`, `anyhow::Error`, and boxed standard errors into protocol `Error`. The serializer flattens an error plus its source chain into JSON fields `message` and `caused-by`, and the deserializer reconstructs a string-typed error chain.

## Dependencies
Uses `serde`, `thiserror`, and standard error traits. It is consumed by the top-level library protocol loop and by helper implementations.

## Integration Points
This error type is what gets serialized back to Cargo when a provider fails. The variant semantics are important because Cargo treats `UrlNotSupported` and `NotFound` as reasons to try another provider, while other variants are fatal.

## Risks
The enum explicitly warns against tuple variants because of serialization needs, so future expansion must preserve protocol shape. Error type information is intentionally lost during serialization, which is pragmatic but means downcasting is impossible after a roundtrip.

## Test/Build Signals
In-file tests cover unknown-kind deserialization and full roundtripping of an `anyhow` error chain, including exact JSON shape. Those tests are the main correctness signal for protocol error stability.
