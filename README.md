<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes" />
    <title>🏦 Банк ФИНАМ - Учёт оргтехники</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet" />
    <style>
        /* ----- БАЗОВЫЕ СТИЛИ ----- */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: #f0f4f9;
            color: #1e293b;
            padding: 20px 16px;
            min-height: 100vh;
        }
        .app-container {
            max-width: 1400px;
            margin: 0 auto;
        }

        /* ----- ЗАГОЛОВОК ----- */
        h1 {
            font-size: 24px;
            font-weight: 700;
            letter-spacing: -0.5px;
            background: linear-gradient(145deg, #ffffff, #f8fafc);
            padding: 14px 24px;
            border-radius: 18px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.04);
            border: 1px solid rgba(255, 255, 255, 0.7);
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 18px;
        }
        h1 .title-left {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        h1 .badge-count {
            background: #e2e8f0;
            padding: 2px 14px;
            border-radius: 40px;
            font-size: 13px;
            font-weight: 600;
            color: #475569;
        }
        .header-actions {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }

        /* ----- КНОПКИ ----- */
        .btn {
            border: none;
            border-radius: 10px;
            font-weight: 600;
            padding: 8px 16px;
            cursor: pointer;
            transition: all 0.15s ease;
            font-size: 13px;
            display: inline-flex;
            align-items: center;
            gap: 5px;
            touch-action: manipulation;
            text-decoration: none;
        }
        .btn:hover {
            transform: translateY(-1px);
        }
        .btn-primary {
            background: #2563eb;
            color: #fff;
        }
        .btn-primary:hover {
            background: #1d4ed8;
            box-shadow: 0 4px 16px rgba(37, 99, 235, 0.3);
        }
        .btn-success {
            background: #0b7e3d;
            color: #fff;
        }
        .btn-success:hover {
            background: #0a6b33;
            box-shadow: 0 4px 16px rgba(11, 126, 61, 0.3);
        }
        .btn-warning {
            background: #f0b300;
            color: #1e293b;
        }
        .btn-warning:hover {
            background: #d69e00;
            box-shadow: 0 4px 16px rgba(240, 179, 0, 0.3);
        }
        .btn-danger {
            background: #dc2626;
            color: #fff;
        }
        .btn-danger:hover {
            background: #b91c1c;
            box-shadow: 0 4px 16px rgba(220, 38, 38, 0.3);
        }
        .btn-outline {
            background: transparent;
            color: #475569;
            border: 1.5px solid #cbd5e1;
        }
        .btn-outline:hover {
            background: #f1f5f9;
            border-color: #94a3b8;
        }
        .btn-sm {
            padding: 5px 12px;
            font-size: 11px;
            border-radius: 8px;
        }
        .btn-xs {
            padding: 3px 8px;
            font-size: 10px;
            border-radius: 6px;
        }
        .btn-danger-sm {
            background: #dc2626;
            color: #fff;
            padding: 4px 10px;
            font-size: 11px;
            border-radius: 8px;
            border: none;
            cursor: pointer;
            transition: 0.15s;
        }
        .btn-danger-sm:hover {
            background: #b91c1c;
        }
        .btn-secondary {
            background: #64748b;
            color: #fff;
        }
        .btn-secondary:hover {
            background: #475569;
        }

        /* ----- ДВУХКОЛОНОЧНЫЙ МАКЕТ ----- */
        .two-columns {
            display: flex;
            gap: 20px;
            align-items: flex-start;
        }
        .col-left {
            flex: 1 1 45%;
            min-width: 280px;
        }
        .col-right {
            flex: 1 1 45%;
            min-width: 280px;
        }

        /* ----- ФИЛЬТРЫ ----- */
        .filters {
            background: #ffffff;
            border-radius: 16px;
            padding: 12px 18px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.03);
            border: 1px solid rgba(226, 232, 240, 0.5);
            display: flex;
            flex-wrap: wrap;
            gap: 10px 16px;
            align-items: center;
            margin-bottom: 18px;
        }
        .filters .filter-group {
            display: flex;
            align-items: center;
            gap: 6px;
            flex: 1 1 160px;
        }
        .filters .filter-group label {
            font-weight: 600;
            font-size: 12px;
            color: #475569;
            white-space: nowrap;
        }
        .filters input,
        .filters select {
            padding: 8px 14px;
            border: 1.5px solid #e2e8f0;
            border-radius: 30px;
            font-size: 13px;
            background: #fafcff;
            font-family: inherit;
            flex: 1;
            min-width: 100px;
            transition: 0.15s;
        }
        .filters input:focus,
        .filters select:focus {
            border-color: #2563eb;
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.08);
            outline: none;
        }

        /* ----- ЗАГОЛОВКИ КОЛОНОК ----- */
        .col-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
            flex-wrap: wrap;
            gap: 8px;
        }
        .col-header h2 {
            font-size: 17px;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .col-header h2 .count {
            font-size: 13px;
            font-weight: 400;
            color: #94a3b8;
        }
        .col-header .actions {
            display: flex;
            gap: 6px;
        }

        /* ----- СПИСОК ОФИСОВ ----- */
        .office-list {
            display: flex;
            flex-direction: column;
            gap: 8px;
            max-height: 55vh;
            overflow-y: auto;
            padding-right: 4px;
        }
        .office-list::-webkit-scrollbar {
            width: 4px;
        }
        .office-list::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 10px;
        }

        .office-card {
            background: #ffffff;
            border-radius: 14px;
            padding: 12px 16px;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
            border: 1px solid rgba(226, 232, 240, 0.5);
            border-left-width: 5px !important;
            cursor: pointer;
            transition: all 0.15s ease;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }
        .office-card:hover {
            background: #f8fafc;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
        }
        .office-card .office-info {
            display: flex;
            align-items: center;
            gap: 10px;
            flex: 1;
            min-width: 120px;
        }
        .office-card .office-info .color-dot {
            width: 16px;
            height: 16px;
            border-radius: 50%;
            border: 2px solid #eef2f6;
            flex-shrink: 0;
        }
        .office-card .office-info .office-name {
            font-size: 13px;
            font-weight: 600;
            line-height: 1.3;
            word-break: break-word;
        }
        .office-card .office-info .mnemonic-badge {
            font-size: 10px;
            font-weight: 500;
            color: #64748b;
            background: #f1f5f9;
            padding: 1px 10px;
            border-radius: 30px;
            letter-spacing: 0.2px;
            white-space: nowrap;
        }
        .office-card .office-actions {
            display: flex;
            gap: 4px;
            flex-shrink: 0;
        }
        .office-card .office-actions .btn {
            font-size: 10px;
            padding: 3px 8px;
            border-radius: 6px;
        }

        /* ----- СПИСОК ИНСТРУКЦИЙ ----- */
        .instr-list {
            display: flex;
            flex-direction: column;
            gap: 8px;
            max-height: 55vh;
            overflow-y: auto;
            padding-right: 4px;
        }
        .instr-list::-webkit-scrollbar {
            width: 4px;
        }
        .instr-list::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 10px;
        }

        .instr-item {
            background: #ffffff;
            border-radius: 14px;
            padding: 12px 16px;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
            border: 1px solid rgba(226, 232, 240, 0.5);
            border-left: 5px solid #2563eb;
            cursor: pointer;
            transition: 0.15s;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }
        .instr-item:hover {
            background: #f8fafc;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
        }
        .instr-item .instr-info {
            flex: 1;
            min-width: 120px;
        }
        .instr-item .instr-info .instr-title {
            font-size: 13px;
            font-weight: 600;
        }
        .instr-item .instr-info .instr-meta {
            font-size: 11px;
            color: #94a3b8;
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
            margin-top: 1px;
        }
        .instr-item .instr-info .instr-meta .type-badge {
            background: #dbeafe;
            color: #2563eb;
            padding: 0 8px;
            border-radius: 30px;
            font-size: 9px;
            font-weight: 600;
            text-transform: uppercase;
        }
        .instr-item .instr-preview {
            font-size: 12px;
            color: #475569;
            max-width: 200px;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
            flex: 1;
            min-width: 80px;
        }
        .instr-item .instr-preview .file-preview-link {
            color: #2563eb;
            text-decoration: none;
            font-weight: 500;
        }
        .instr-item .instr-preview .file-preview-link:hover {
            text-decoration: underline;
        }
        .instr-item .instr-actions {
            display: flex;
            gap: 4px;
            flex-shrink: 0;
        }
        .instr-item .instr-actions .btn {
            font-size: 10px;
            padding: 3px 8px;
            border-radius: 6px;
        }

        /* ----- ПУСТЫЕ СОСТОЯНИЯ ----- */
        .empty-state {
            text-align: center;
            padding: 30px 16px;
            color: #94a3b8;
            background: #ffffff;
            border-radius: 14px;
            border: 2px dashed #e2e8f0;
        }
        .empty-state .empty-icon {
            font-size: 36px;
            margin-bottom: 4px;
        }
        .empty-state h4 {
            color: #475569;
            font-weight: 600;
            font-size: 15px;
        }
        .empty-state p {
            font-size: 13px;
            margin-top: 2px;
        }

        /* ============================================================
           МОДАЛЬНЫЕ ОКНА
           ============================================================ */
        .modal-overlay {
            position: fixed;
            inset: 0;
            background: rgba(15, 23, 42, 0.5);
            backdrop-filter: blur(6px);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            padding: 16px;
            animation: fadeIn 0.2s ease;
        }
        .modal-overlay.open {
            display: flex;
        }

        .modal {
            background: rgba(255, 255, 255, 0.97);
            border-radius: 24px;
            padding: 28px 26px 26px;
            max-width: 620px;
            width: 100%;
            max-height: 95vh;
            overflow-y: auto;
            box-shadow: 0 30px 80px rgba(0, 0, 0, 0.15);
            border: 1px solid rgba(255, 255, 255, 0.5);
        }
        .modal::-webkit-scrollbar {
            width: 4px;
        }
        .modal::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 10px;
        }
        .modal h2 {
            font-size: 20px;
            font-weight: 700;
            letter-spacing: -0.3px;
            margin-bottom: 18px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .modal .field {
            margin-bottom: 12px;
        }
        .modal .field label {
            display: block;
            font-weight: 600;
            font-size: 12px;
            margin-bottom: 3px;
            color: #334155;
        }
        .modal .field input,
        .modal .field select,
        .modal .field textarea {
            width: 100%;
            padding: 10px 14px;
            border: 1.5px solid #e2e8f0;
            border-radius: 12px;
            font-size: 14px;
            font-family: inherit;
            background: #fafcff;
            transition: 0.15s;
        }
        .modal .field textarea {
            min-height: 120px;
            resize: vertical;
        }
        .modal .field input:focus,
        .modal .field select:focus,
        .modal .field textarea:focus {
            border-color: #2563eb;
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.08);
            outline: none;
        }
        .modal .field input[readonly] {
            background: #f1f5f9;
            color: #475569;
        }
        .modal .row2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
        }
        .modal .row3 {
            display: grid;
            grid-template-columns: 1fr 1fr 1fr;
            gap: 12px;
        }
        .modal .form-section-title {
            font-weight: 600;
            font-size: 13px;
            color: #2563eb;
            margin: 4px 0 2px;
            padding-bottom: 3px;
            border-bottom: 2px solid #eef2f6;
        }
        .modal .btn-group {
            display: flex;
            gap: 10px;
            margin-top: 18px;
            flex-wrap: wrap;
        }
        .modal .btn-group .btn {
            flex: 1;
            justify-content: center;
            min-width: 80px;
        }

        /* ----- ДЕТАЛИ ОФИСА ----- */
        #detailModal .modal {
            max-width: 560px;
            padding: 0;
            overflow: hidden;
        }

        .detail-modal-header {
            background: #f8fafc;
            padding: 20px 24px 16px;
            border-bottom: 1px solid #eef2f6;
            position: relative;
        }
        .detail-modal-header .detail-title {
            font-size: 18px;
            font-weight: 700;
            color: #0f172a;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .detail-modal-header .detail-title .color-indicator {
            width: 14px;
            height: 14px;
            border-radius: 50%;
            border: 2px solid #e2e8f0;
            flex-shrink: 0;
        }
        .detail-modal-header .detail-sub {
            font-size: 14px;
            color: #64748b;
            margin-top: 2px;
            padding-left: 24px;
        }
        .detail-modal-header .detail-close {
            position: absolute;
            top: 16px;
            right: 20px;
            background: none;
            border: none;
            font-size: 24px;
            color: #94a3b8;
            cursor: pointer;
            transition: 0.15s;
            line-height: 1;
        }
        .detail-modal-header .detail-close:hover {
            color: #1e293b;
        }

        .detail-modal-body {
            padding: 16px 24px 20px;
            overflow-y: auto;
            flex: 1;
        }

        .detail-equip-group {
            margin-bottom: 6px;
        }
        .detail-equip-group .equip-head {
            font-size: 15px;
            font-weight: 600;
            color: #0f172a;
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 1px;
        }
        .detail-equip-group .equip-head .empty-mark {
            font-weight: 400;
            color: #94a3b8;
            font-size: 14px;
        }
        .detail-equip-group .equip-body {
            font-size: 14px;
            color: #334155;
            padding-left: 28px;
            line-height: 1.6;
        }
        .detail-equip-group .equip-body .sn {
            color: #64748b;
            font-weight: 400;
        }
        .detail-equip-group .equip-body .specs {
            font-weight: 500;
            color: #0f172a;
        }
        .detail-equip-divider {
            border: none;
            border-top: 1px solid #f1f5f9;
            margin: 4px 0 6px 0;
        }

        .detail-network {
            margin-top: 8px;
            padding-top: 10px;
            border-top: 2px solid #f1f5f9;
        }
        .detail-network .net-row {
            display: flex;
            gap: 16px;
            flex-wrap: wrap;
            font-size: 14px;
            padding: 2px 0;
        }
        .detail-network .net-row .net-label {
            font-weight: 600;
            color: #475569;
            min-width: 60px;
        }
        .detail-network .net-row .net-value {
            color: #1e293b;
            font-weight: 500;
        }

        .detail-cord-row {
            margin-top: 6px;
            padding-top: 8px;
            border-top: 2px solid #f1f5f9;
            font-size: 15px;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .detail-cord-row .cord-yes {
            color: #0b7e3d;
        }
        .detail-cord-row .cord-no {
            color: #94a3b8;
        }

        .detail-timestamp {
            font-size: 12px;
            color: #94a3b8;
            text-align: right;
            margin-top: 12px;
            padding-top: 8px;
            border-top: 1px solid #f1f5f9;
        }

        .detail-modal-footer {
            display: flex;
            gap: 10px;
            padding: 12px 24px 20px;
            border-top: 1px solid #eef2f6;
            flex-wrap: wrap;
            background: #fafcff;
        }
        .detail-modal-footer .btn {
            flex: 1;
            justify-content: center;
            min-width: 80px;
        }

        /* ----- ДЕТАЛИ ИНСТРУКЦИИ ----- */
        #instrDetailModal .modal {
            max-width: 750px;
            padding: 0;
            overflow: hidden;
        }

        .instr-detail-header {
            background: #f8fafc;
            padding: 18px 24px 14px;
            border-bottom: 1px solid #eef2f6;
            position: relative;
        }
        .instr-detail-header .instr-detail-title {
            font-size: 18px;
            font-weight: 700;
            color: #0f172a;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .instr-detail-header .instr-detail-close {
            position: absolute;
            top: 14px;
            right: 20px;
            background: none;
            border: none;
            font-size: 24px;
            color: #94a3b8;
            cursor: pointer;
            transition: 0.15s;
            line-height: 1;
        }
        .instr-detail-header .instr-detail-close:hover {
            color: #1e293b;
        }

        .instr-detail-body {
            padding: 20px 24px 16px;
            overflow-y: auto;
            flex: 1;
            font-size: 14px;
            line-height: 1.7;
            color: #1e293b;
        }
        .instr-detail-body .step {
            margin-bottom: 16px;
            padding: 12px 16px;
            background: #f8fafc;
            border-radius: 12px;
            border-left: 4px solid #2563eb;
        }
        .instr-detail-body .step .step-num {
            font-weight: 700;
            color: #2563eb;
            font-size: 13px;
            display: block;
            margin-bottom: 4px;
        }
        .instr-detail-body .step .step-text {
            font-size: 14px;
            line-height: 1.6;
        }
        .instr-detail-body img {
            max-width: 100%;
            height: auto;
            border-radius: 12px;
            border: 1px solid #e2e8f0;
            margin: 10px 0;
            display: block;
        }
        .instr-detail-body .instr-text {
            white-space: pre-wrap;
            word-break: break-word;
        }
        .instr-detail-body .file-display {
            text-align: center;
            padding: 20px;
            background: #f8fafc;
            border-radius: 12px;
            margin: 8px 0;
        }
        .instr-detail-body .file-display a {
            font-size: 16px;
            font-weight: 600;
            color: #2563eb;
            text-decoration: none;
        }
        .instr-detail-body .file-display a:hover {
            text-decoration: underline;
        }
        .instr-detail-body .instr-meta-bottom {
            font-size: 13px;
            color: #94a3b8;
            margin-top: 12px;
            padding-top: 8px;
            border-top: 1px solid #f1f5f9;
        }
        .instr-detail-body .success {
            background: #d1fae5;
            border-left-color: #0b7e3d;
        }

        .instr-detail-footer {
            display: flex;
            gap: 10px;
            padding: 12px 24px 20px;
            border-top: 1px solid #eef2f6;
            flex-wrap: wrap;
            background: #fafcff;
        }
        .instr-detail-footer .btn {
            flex: 1;
            justify-content: center;
            min-width: 80px;
        }

        /* ----- СПРАВОЧНИКИ ----- */
        #catalogModal .modal {
            max-width: 700px;
        }

        .catalog-tabs {
            display: flex;
            gap: 4px;
            margin-bottom: 16px;
            border-bottom: 2px solid #eef2f6;
            padding-bottom: 0;
            flex-wrap: wrap;
        }
        .catalog-tabs .tab-btn {
            padding: 8px 18px;
            border: none;
            background: transparent;
            font-weight: 600;
            font-size: 13px;
            color: #94a3b8;
            cursor: pointer;
            border-bottom: 3px solid transparent;
            transition: 0.15s;
            font-family: inherit;
            border-radius: 8px 8px 0 0;
        }
        .catalog-tabs .tab-btn:hover {
            color: #475569;
            background: #f1f5f9;
        }
        .catalog-tabs .tab-btn.active {
            color: #2563eb;
            border-bottom-color: #2563eb;
            background: transparent;
        }

        .catalog-tab-content {
            display: none;
            animation: fadeSlide 0.25s ease;
        }
        .catalog-tab-content.active {
            display: block;
        }

        .catalog-add-row {
            display: flex;
            gap: 10px;
            margin-bottom: 12px;
            flex-wrap: wrap;
        }
        .catalog-add-row input {
            flex: 1;
            min-width: 180px;
            padding: 8px 14px;
            border: 1.5px solid #e2e8f0;
            border-radius: 10px;
            font-size: 13px;
            font-family: inherit;
        }
        .catalog-add-row input:focus {
            border-color: #2563eb;
            outline: none;
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.08);
        }

        .catalog-list {
            display: flex;
            flex-direction: column;
            gap: 6px;
            max-height: 300px;
            overflow-y: auto;
        }
        .catalog-list::-webkit-scrollbar {
            width: 4px;
        }
        .catalog-list::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 10px;
        }

        .catalog-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 8px 14px;
            background: #f8fafc;
            border-radius: 10px;
            border: 1px solid #eef2f6;
            transition: 0.15s;
        }
        .catalog-item:hover {
            background: #f1f5f9;
        }
        .catalog-item .cat-name {
            font-size: 13px;
            font-weight: 500;
        }
        .catalog-item .cat-actions {
            display: flex;
            gap: 4px;
        }
        .catalog-item .cat-actions .btn {
            font-size: 10px;
            padding: 2px 8px;
            border-radius: 6px;
        }

        .catalog-empty {
            text-align: center;
            padding: 20px;
            color: #94a3b8;
            font-size: 13px;
        }

        /* ----- ВЫБОР ЦВЕТА ----- */
        .color-picker {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
            margin: 4px 0 2px;
        }
        .color-picker .cp-btn {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            border: 3px solid #eef2f6;
            cursor: pointer;
            transition: 0.15s;
        }
        .color-picker .cp-btn:hover {
            transform: scale(1.08);
        }
        .color-picker .cp-btn.active {
            border-color: #1e293b;
            box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.15);
        }

        /* ----- ПОДСКАЗКА ДЛЯ КАРТИНОК ----- */
        .image-hint {
            font-size: 12px;
            color: #94a3b8;
            margin-top: 4px;
            padding: 8px 12px;
            background: #f8fafc;
            border-radius: 8px;
            border-left: 3px solid #2563eb;
        }
        .image-hint code {
            background: #eef2f6;
            padding: 2px 6px;
            border-radius: 4px;
            font-size: 11px;
        }

        /* ----- АНИМАЦИИ ----- */
        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }
        @keyframes fadeSlide {
            from {
                opacity: 0;
                transform: translateY(8px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* ----- АДАПТИВ ----- */
        @media (max-width: 768px) {
            .two-columns {
                flex-direction: column;
            }
            .col-left,
            .col-right {
                flex: 1 1 100%;
                min-width: 0;
            }
            .office-list,
            .instr-list {
                max-height: 40vh;
            }
            .filters {
                flex-direction: column;
                align-items: stretch;
            }
            .filters .filter-group {
                flex: 1 1 auto;
            }
            h1 {
                font-size: 18px;
                padding: 12px 16px;
            }
            .modal {
                padding: 20px 16px;
            }
            .modal .row2 {
                grid-template-columns: 1fr;
                gap: 8px;
            }
            .modal .row3 {
                grid-template-columns: 1fr 1fr;
                gap: 8px;
            }
            .office-card .office-info .office-name {
                font-size: 12px;
            }
            .instr-item .instr-preview {
                max-width: 100%;
                white-space: normal;
            }
            .header-actions .btn {
                font-size: 11px;
                padding: 6px 12px;
            }
            #detailModal .modal,
            #instrDetailModal .modal,
            #catalogModal .modal {
                max-width: 100%;
                margin: 10px;
                border-radius: 16px;
            }
            .detail-modal-header,
            .instr-detail-header {
                padding: 14px 16px 10px;
            }
            .detail-modal-header .detail-title,
            .instr-detail-header .instr-detail-title {
                font-size: 16px;
            }
            .detail-modal-body,
            .instr-detail-body {
                padding: 12px 16px 14px;
            }
            .detail-modal-footer,
            .instr-detail-footer {
                padding: 10px 16px 14px;
            }
            .detail-equip-group .equip-body {
                padding-left: 20px;
            }
            .instr-detail-body .step {
                padding: 10px 12px;
            }
            .col-header .actions .btn-danger-sm {
                font-size: 10px;
                padding: 3px 8px;
            }
            .catalog-tabs .tab-btn {
                padding: 6px 12px;
                font-size: 12px;
            }
            .detail-network .net-row {
                flex-direction: column;
                gap: 2px;
            }
        }

        @media (max-width: 480px) {
            body {
                padding: 10px 8px;
            }
            .office-card {
                padding: 10px 12px;
            }
            .instr-item {
                padding: 10px 12px;
            }
            .col-header h2 {
                font-size: 15px;
            }
            .catalog-add-row {
                flex-direction: column;
            }
            .catalog-add-row input {
                min-width: auto;
                width: 100%;
            }
            .modal .row3 {
                grid-template-columns: 1fr;
            }
        }

        /* ----- СКРОЛЛБАР ----- */
        ::-webkit-scrollbar {
            width: 4px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 10px;
        }

        /* ----- ЭКСПОРТ ДРОПДАУН ----- */
        .export-dropdown {
            position: relative;
            display: inline-block;
        }
        .export-dropdown-content {
            display: none;
            position: absolute;
            right: 0;
            top: 110%;
            background: #ffffff;
            border-radius: 12px;
            box-shadow: 0 12px 40px rgba(0, 0, 0, 0.12);
            border: 1px solid #e2e8f0;
            min-width: 160px;
            z-index: 10;
            overflow: hidden;
        }
        .export-dropdown-content.open {
            display: block;
        }
        .export-dropdown-content .btn {
            display: flex;
            width: 100%;
            border-radius: 0;
            padding: 10px 16px;
            background: transparent;
            color: #1e293b;
            font-size: 13px;
            justify-content: flex-start;
            border-bottom: 1px solid #f1f5f9;
        }
        .export-dropdown-content .btn:last-child {
            border-bottom: none;
        }
        .export-dropdown-content .btn:hover {
            background: #f1f5f9;
            transform: none;
            box-shadow: none;
        }

        .file-upload-wrapper {
            position: relative;
            display: inline-block;
        }
        .file-upload-wrapper input[type="file"] {
            position: absolute;
            left: 0;
            top: 0;
            opacity: 0;
            width: 100%;
            height: 100%;
            cursor: pointer;
        }
        .file-list {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            margin-top: 6px;
        }
        .file-list .file-tag {
            background: #eef2f6;
            padding: 2px 10px;
            border-radius: 30px;
            font-size: 12px;
            display: flex;
            align-items: center;
            gap: 4px;
        }
        .file-list .file-tag .remove-file {
            cursor: pointer;
            color: #dc2626;
            font-weight: 700;
            margin-left: 4px;
        }
    </style>
</head>
<body>
    <div class="app-container">

        <!-- ====== ЗАГОЛОВОК ====== -->
        <h1>
            <span class="title-left">
                🏦 Банк ФИНАМ
                <span class="badge-count" id="totalBadge">0</span>
            </span>
            <span class="header-actions">
                <button class="btn btn-success" onclick="openAddOfficeModal()">➕ Добавить офис</button>
                <button class="btn btn-primary" onclick="openAddInstructionModal()">📋 Добавить инструкцию</button>
                <button class="btn btn-secondary" onclick="openCatalogModal()">📚 Справочники</button>

                <div class="export-dropdown">
                    <button class="btn btn-outline btn-sm" onclick="toggleExportMenu()">📤 Экспорт ▾</button>
                    <div class="export-dropdown-content" id="exportMenu">
                        <button class="btn" onclick="exportData('json')">📄 JSON</button>
                        <button class="btn" onclick="exportData('csv')">📊 CSV (офисы)</button>
                        <button class="btn" onclick="exportData('csv-instr')">📊 CSV (инструкции)</button>
                        <button class="btn" onclick="exportData('html')">🌐 HTML (отчёт)</button>
                        <button class="btn" onclick="exportData('txt')">📝 TXT</button>
                    </div>
                </div>

                <button class="btn btn-outline btn-sm" onclick="document.getElementById('importFile').click()">📥 Импорт</button>
                <input type="file" id="importFile" accept=".json" style="display:none" onchange="importData(event)" />
            </span>
        </h1>

        <!-- ====== ФИЛЬТРЫ ====== -->
        <div class="filters">
            <div class="filter-group">
                <label>🔍</label>
                <input type="text" id="filterInput" placeholder="Поиск по офису..." oninput="renderOffices()" />
            </div>
            <div class="filter-group">
                <label>🏢</label>
                <select id="filterOffice" onchange="renderOffices()">
                    <option value="">Все офисы</option>
                </select>
            </div>
            <button class="btn btn-outline btn-sm" onclick="resetFilters()">Сбросить</button>
        </div>

        <!-- ====== ДВЕ КОЛОНКИ ====== -->
        <div class="two-columns">

            <!-- ЛЕВАЯ КОЛОНКА: Офисы -->
            <div class="col-left">
                <div class="col-header">
                    <h2>🏢 Офисы <span class="count" id="officesCount">(0)</span></h2>
                </div>
                <div class="office-list" id="officeList"></div>
            </div>

            <!-- ПРАВАЯ КОЛОНКА: Инструкции -->
            <div class="col-right">
                <div class="col-header">
                    <h2>📋 Инструкции <span class="count" id="instrTotalCount">(0)</span></h2>
                    <div class="actions">
                        <button class="btn-danger-sm" onclick="clearAllInstructions()">🗑️ Очистить все</button>
                    </div>
                </div>
                <div class="instr-list" id="instructionsList"></div>
            </div>

        </div>

        <!-- ====== МОДАЛЬНОЕ ОКНО: Детали офиса ====== -->
        <div class="modal-overlay" id="detailModal">
            <div class="modal">
                <div class="detail-modal-header">
                    <button class="detail-close" onclick="closeModal('detailModal')">✕</button>
                    <div class="detail-title">
                        <span class="color-indicator" id="detailColor" style="background:#2563eb;"></span>
                        <span id="detailOfficeName">Название офиса</span>
                    </div>
                    <div class="detail-sub" id="detailMnemonicLabel">—</div>
                </div>
                <div class="detail-modal-body" id="detailEquipBody"></div>
                <div class="detail-timestamp" id="detailTimestamp">—</div>
                <div class="detail-modal-footer">
                    <button class="btn btn-warning" id="detailEditBtn" onclick="editFromDetail()">✏️ Редактировать</button>
                    <button class="btn btn-danger" onclick="deleteFromDetail()">🗑️ Удалить</button>
                    <button class="btn btn-outline" onclick="closeModal('detailModal')">✕ Закрыть</button>
                </div>
            </div>
        </div>

        <!-- ====== МОДАЛЬНОЕ ОКНО: Детали инструкции ====== -->
        <div class="modal-overlay" id="instrDetailModal">
            <div class="modal">
                <div class="instr-detail-header">
                    <button class="instr-detail-close" onclick="closeModal('instrDetailModal')">✕</button>
                    <div class="instr-detail-title" id="instrDetailTitle">📋 Инструкция</div>
                </div>
                <div class="instr-detail-body" id="instrDetailBody"></div>
                <div class="instr-detail-footer">
                    <button class="btn btn-warning" id="instrDetailEditBtn" onclick="editInstrFromDetail()">✏️ Редактировать</button>
                    <button class="btn btn-danger" onclick="deleteInstrFromDetail()">🗑️ Удалить</button>
                    <button class="btn btn-outline" onclick="closeModal('instrDetailModal')">✕ Закрыть</button>
                </div>
            </div>
        </div>

        <!-- ====== МОДАЛЬНОЕ ОКНО: Справочники ====== -->
        <div class="modal-overlay" id="catalogModal">
            <div class="modal">
                <h2>📚 Справочники моделей</h2>

                <div class="catalog-tabs" id="catalogTabs">
                    <button class="tab-btn active" data-tab="pc" onclick="switchCatalogTab('pc')">🖥️ ПК</button>
                    <button class="tab-btn" data-tab="monitor" onclick="switchCatalogTab('monitor')">🖥️ Мониторы</button>
                    <button class="tab-btn" data-tab="mfu" onclick="switchCatalogTab('mfu')">🖨️ МФУ</button>
                    <button class="tab-btn" data-tab="mic" onclick="switchCatalogTab('mic')">🎤 Микрофоны</button>
                </div>

                <div class="catalog-tab-content active" id="tab-pc">
                    <div class="catalog-add-row">
                        <input type="text" id="newPcModel" placeholder="Название модели ПК..." />
                        <button class="btn btn-success btn-sm" onclick="addCatalogItem('pc')">➕ Добавить</button>
                    </div>
                    <div class="catalog-list" id="catalogListPc"></div>
                </div>

                <div class="catalog-tab-content" id="tab-monitor">
                    <div class="catalog-add-row">
                        <input type="text" id="newMonitorModel" placeholder="Название модели монитора..." />
                        <button class="btn btn-success btn-sm" onclick="addCatalogItem('monitor')">➕ Добавить</button>
                    </div>
                    <div class="catalog-list" id="catalogListMonitor"></div>
                </div>

                <div class="catalog-tab-content" id="tab-mfu">
                    <div class="catalog-add-row">
                        <input type="text" id="newMfuModel" placeholder="Название модели МФУ..." />
                        <button class="btn btn-success btn-sm" onclick="addCatalogItem('mfu')">➕ Добавить</button>
                    </div>
                    <div class="catalog-list" id="catalogListMfu"></div>
                </div>

                <div class="catalog-tab-content" id="tab-mic">
                    <div class="catalog-add-row">
                        <input type="text" id="newMicModel" placeholder="Название модели микрофона..." />
                        <button class="btn btn-success btn-sm" onclick="addCatalogItem('mic')">➕ Добавить</button>
                    </div>
                    <div class="catalog-list" id="catalogListMic"></div>
                </div>

                <div class="btn-group" style="margin-top:16px;">
                    <button class="btn btn-outline" onclick="closeModal('catalogModal')">✕ Закрыть</button>
                </div>
            </div>
        </div>

        <!-- ====== МОДАЛЬНОЕ ОКНО: Офис (добавление/редактирование) ====== -->
        <div class="modal-overlay" id="officeModal">
            <div class="modal">
                <h2 id="officeModalTitle">➕ Добавление офиса</h2>
                <form id="officeForm" onsubmit="saveOffice(event)">
                    <div class="field">
                        <label>🏢 ШАГ 1: Выберите офис *</label>
                        <select id="f_office" required onchange="syncMnemonic()">
                            <option value="">-- Выберите офис --</option>
                        </select>
                    </div>
                    <div class="field">
                        <label>🔑 Мнемоника</label>
                        <input type="text" id="f_mnemonic" readonly />
                    </div>

                    <div class="form-section-title">🖥️ ШАГ 2: Персональный компьютер</div>
                    <div class="field">
                        <label>Модель ПК</label>
                        <input type="text" id="f_pc_model" placeholder="Выберите или введите модель..." list="pcModelList" />
                        <datalist id="pcModelList"></datalist>
                    </div>
                    <div class="row2">
                        <div class="field">
                            <label>Серийный номер</label>
                            <input type="text" id="f_pc_sn" placeholder="SN-HP400G9-001" />
                        </div>
                        <div class="field">
                            <label>ОЗУ (ГБ)</label>
                            <input type="text" id="f_pc_ram" placeholder="8" />
                        </div>
                    </div>
                    <div class="field">
                        <label>Процессор</label>
                        <input type="text" id="f_pc_cpu" placeholder="i3-13100T" />
                    </div>

                    <div class="form-section-title">🖥️ ШАГ 3: Монитор</div>
                    <div class="field">
                        <label>Модель монитора</label>
                        <input type="text" id="f_mon_model" placeholder="Выберите или введите модель..." list="monitorModelList" />
                        <datalist id="monitorModelList"></datalist>
                    </div>
                    <div class="field">
                        <label>Серийный номер</label>
                        <input type="text" id="f_mon_sn" placeholder="SN-MON-001" />
                    </div>

                    <div class="form-section-title">🖨️ ШАГ 4: МФУ (принтер)</div>
                    <div class="field">
                        <label>Модель МФУ</label>
                        <input type="text" id="f_mfu_model" placeholder="Выберите или введите модель..." list="mfuModelList" />
                        <datalist id="mfuModelList"></datalist>
                    </div>
                    <div class="field">
                        <label>Серийный номер</label>
                        <input type="text" id="f_mfu_sn" placeholder="SN-MFU-001" />
                    </div>

                    <div class="form-section-title">🎤 ШАГ 5: Микрофон</div>
                    <div class="field">
                        <label>Модель микрофона</label>
                        <input type="text" id="f_mic_model" placeholder="Выберите или введите модель..." list="micModelList" />
                        <datalist id="micModelList"></datalist>
                    </div>
                    <div class="field">
                        <label>Серийный номер</label>
                        <input type="text" id="f_mic_sn" placeholder="SN-MIC-001" />
                    </div>

                    <div class="form-section-title">🌐 ШАГ 6: Сетевые настройки</div>
                    <div class="row3">
                        <div class="field">
                            <label>IP-адрес</label>
                            <input type="text" id="f_ip" placeholder="192.168.1.100" />
                        </div>
                        <div class="field">
                            <label>Маска</label>
                            <input type="text" id="f_mask" placeholder="255.255.255.0" />
                        </div>
                        <div class="field">
                            <label>Шлюз</label>
                            <input type="text" id="f_gateway" placeholder="192.168.1.1" />
                        </div>
                    </div>

                    <div class="form-section-title">🔌 ШАГ 7: Аккорд</div>
                    <div class="field">
                        <label>Наличие аккорда (сетевой фильтр)</label>
                        <select id="f_cord">
                            <option value="Нет">Нет</option>
                            <option value="Есть">Есть</option>
                        </select>
                    </div>

                    <div class="field">
                        <label>🎨 Цвет карточки</label>
                        <div class="color-picker" id="colorPicker">
                            <div class="cp-btn active" style="background:#2563eb" data-color="#2563eb"></div>
                            <div class="cp-btn" style="background:#16a34a" data-color="#16a34a"></div>
                            <div class="cp-btn" style="background:#dc2626" data-color="#dc2626"></div>
                            <div class="cp-btn" style="background:#f59e0b" data-color="#f59e0b"></div>
                            <div class="cp-btn" style="background:#8b5cf6" data-color="#8b5cf6"></div>
                            <div class="cp-btn" style="background:#ec4899" data-color="#ec4899"></div>
                            <div class="cp-btn" style="background:#14b8a6" data-color="#14b8a6"></div>
                            <div class="cp-btn" style="background:#f97316" data-color="#f97316"></div>
                        </div>
                        <input type="hidden" id="f_color" value="#2563eb" />
                    </div>

                    <input type="hidden" id="f_edit_id" value="" />

                    <div class="btn-group">
                        <button type="submit" class="btn btn-success" id="officeSubmitBtn">💾 Сохранить</button>
                        <button type="button" class="btn btn-outline" onclick="closeModal('officeModal')">Отмена</button>
                    </div>
                </form>
            </div>
        </div>

        <!-- ====== МОДАЛЬНОЕ ОКНО: Инструкция (добавление/редактирование) ====== -->
        <div class="modal-overlay" id="instructionModal">
            <div class="modal">
                <h2 id="instrModalTitle">📋 Добавление инструкции</h2>
                <form id="instrForm" onsubmit="saveInstruction(event)">
                    <div class="field">
                        <label>📝 Название инструкции *</label>
                        <input type="text" id="f_instr_title" placeholder="Введите название..." required />
                    </div>
                    <div class="field">
                        <label>📄 Текст инструкции (с поддержкой картинок)</label>
                        <textarea id="f_instr_text" placeholder="Введите текст инструкции..."></textarea>
                        <div class="image-hint">
                            💡 Для вставки картинок используйте HTML-тег: <code>&lt;img src=&quot;data:image/png;base64,...&quot; /&gt;</code>
                            <br />Или просто вставьте ссылку на изображение в интернете
                        </div>
                    </div>
                    <div class="field">
                        <label>📎 Прикрепить файл (необязательно)</label>
                        <div class="file-upload-wrapper">
                            <button type="button" class="btn btn-outline btn-sm" onclick="document.getElementById('instrFileInput').click()">Выбрать файл</button>
                            <input type="file" id="instrFileInput" onchange="handleInstrFile(event)" />
                        </div>
                        <div class="file-list" id="instrFileList"></div>
                        <input type="hidden" id="f_instr_file" value="" />
                    </div>

                    <input type="hidden" id="f_instr_edit_id" value="" />

                    <div class="btn-group">
                        <button type="submit" class="btn btn-success" id="instrSubmitBtn">💾 Сохранить</button>
                        <button type="button" class="btn btn-outline" onclick="closeModal('instructionModal')">Отмена</button>
                    </div>
                </form>
            </div>
        </div>

    </div>

    <script>
        // ============================================================
        // 1. ДАННЫЕ
        // ============================================================

        const OFFICES = [
            { name: 'ДО АО "Банк ФИНАМ" в г. Благовещенск', mnemonic: 'EBS-BLG' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Брянск', mnemonic: 'EBS-BRY' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Владивосток', mnemonic: 'EBS-VVK' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Владикавказ', mnemonic: 'EBS-VLZ' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Владимир', mnemonic: 'EBS-VLA' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Волгоград', mnemonic: 'EBS-VLG' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Воронеж', mnemonic: 'EBS-VRN' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Екатеринбург', mnemonic: 'EBS-EKB' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Иваново', mnemonic: 'EBS-IVN' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Ижевск', mnemonic: 'EBS-IZH' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Иркутск', mnemonic: 'EBS-IRK' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Казань - 2', mnemonic: 'EBS-KZN2' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Казань', mnemonic: 'EBS-KZN' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Калининград', mnemonic: 'EBS-KLD' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Краснодар', mnemonic: 'EBS-KRD' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Красноярск', mnemonic: 'EBS-KRN' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Магнитогорск', mnemonic: 'EBS-MGK' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Набережные Челны', mnemonic: 'EBS-NCH' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Нижневартовск', mnemonic: 'EBS-NVT' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Нижний Новгород', mnemonic: 'EBS-NIZ' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Новороссийск', mnemonic: 'EBS-NVR' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Новосибирск', mnemonic: 'EBS-NSK' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Омск', mnemonic: 'EBS-OMS' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Оренбург', mnemonic: 'ENS-ORB' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Пенза', mnemonic: 'EBS-PNZ' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Пермь', mnemonic: 'EBS-PRM' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Пятигорск', mnemonic: 'EBS-PTK' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Ростов-на-Дону', mnemonic: 'EBS-ROV' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Рязань', mnemonic: 'EBS-RZN' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Самара', mnemonic: 'EBS-SAM' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Санкт-Петербург', mnemonic: 'EBS-SPB' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Саранск', mnemonic: 'EBS-SRN' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Саратов', mnemonic: 'ENS-SRT' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Сочи', mnemonic: 'EBS-SCH' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Ставрополь', mnemonic: 'EBS-STL' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Сургут', mnemonic: 'EBS-SRG' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Тольятти', mnemonic: 'EBS-TLT' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Томск', mnemonic: 'EBS-TMK' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Тюмень', mnemonic: 'EBS-TUM' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Ульяновск', mnemonic: 'EBS-ULK' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Уфа', mnemonic: 'EBS-UFA' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Хабаровск', mnemonic: 'EBS-HBK' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Чебоксары', mnemonic: 'EBS-CHB' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Челябинск', mnemonic: 'EBS-CHE' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Ярославль', mnemonic: 'EBS-YAR' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Вологда', mnemonic: 'EBS-VLD' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Киров', mnemonic: 'EBS-KRV' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Смоленск', mnemonic: 'EBS-SMK' },
            { name: 'ДО АО "Банк ФИНАМ" в г. Тула', mnemonic: 'EBS-TUL' }
        ];

        const DEFAULT_CATALOG = {
            pc: ['HP Pro Mini 400 G9', 'HP EliteBook 840 G8', 'Lenovo ThinkPad T14', 'Dell OptiPlex 7080'],
            monitor: ['Philips 223V5L', 'Dell P2419H', 'Samsung S24R350', 'LG 24MK430H'],
            mfu: ['HP LaserJet MFP M140', 'Xerox WorkCentre 6027', 'Canon MF3010', 'Brother DCP-L2540DW'],
            mic: ['Razer Mini V3', 'Jabra Speak 510', 'Logitech C920', 'Sennheiser SC 660']
        };

        const DEFAULTS = {
            pc_model: 'HP Pro Mini 400 G9',
            pc_cpu: 'i3-13100T',
            pc_ram: '8',
            mon_model: 'Philips 223V5L',
            mic_model: 'Razer Mini V3',
            ip: '192.168.1.100',
            mask: '255.255.255.0',
            gateway: '192.168.1.1'
        };

        let records = [];
        let instructions = [];
        let catalog = {};
        let selectedId = null;
        let selectedInstrId = null;
        let instrFileData = null;

        // ============================================================
        // 2. ЗАГРУЗКА / СОХРАНЕНИЕ
        // ============================================================

        function loadData() {
            try {
                const raw = localStorage.getItem('finam_equipment');
                records = raw ? JSON.parse(raw) : [];
            } catch {
                records = [];
            }
            try {
                const rawInstr = localStorage.getItem('finam_instructions');
                instructions = rawInstr ? JSON.parse(rawInstr) : [];
            } catch {
                instructions = [];
            }
            try {
                const rawCatalog = localStorage.getItem('finam_catalog');
                catalog = rawCatalog ? JSON.parse(rawCatalog) : {};
                for (const key of ['pc', 'monitor', 'mfu', 'mic']) {
                    if (!catalog[key] || catalog[key].length === 0) {
                        catalog[key] = [...DEFAULT_CATALOG[key]];
                    }
                }
            } catch {
                catalog = {};
                for (const key of ['pc', 'monitor', 'mfu', 'mic']) {
                    catalog[key] = [...DEFAULT_CATALOG[key]];
                }
            }
        }

        function saveData() {
            localStorage.setItem('finam_equipment', JSON.stringify(records));
            localStorage.setItem('finam_instructions', JSON.stringify(instructions));
            localStorage.setItem('finam_catalog', JSON.stringify(catalog));
            updateBadges();
            updateCatalogLists();
        }

        function updateBadges() {
            document.getElementById('totalBadge').textContent = records.length;
            document.getElementById('officesCount').textContent = `(${records.length})`;
            document.getElementById('instrTotalCount').textContent = `(${instructions.length})`;
        }

        // ============================================================
        // 3. ИНИЦИАЛИЗАЦИЯ
        // ============================================================

        function init() {
            loadData();
            populateOfficeSelects();
            populateFilterOffice();
            setupColorPicker();
            renderOffices();
            renderInstructions();
            updateBadges();
            updateCatalogLists();
            updateDatalists();
        }

        // ============================================================
        // 4. СПРАВОЧНИКИ
        // ============================================================

        function openCatalogModal() {
            renderCatalogLists();
            openModal('catalogModal');
        }

        function switchCatalogTab(tab) {
            document.querySelectorAll('.catalog-tabs .tab-btn').forEach(b => {
                b.classList.toggle('active', b.dataset.tab === tab);
            });
            document.querySelectorAll('.catalog-tab-content').forEach(c => {
                c.classList.toggle('active', c.id === 'tab-' + tab);
            });
        }

        function renderCatalogLists() {
            renderCatalogList('pc', 'catalogListPc');
            renderCatalogList('monitor', 'catalogListMonitor');
            renderCatalogList('mfu', 'catalogListMfu');
            renderCatalogList('mic', 'catalogListMic');
        }

        function renderCatalogList(type, containerId) {
            const container = document.getElementById(containerId);
            const items = catalog[type] || [];
            if (items.length === 0) {
                container.innerHTML = `<div class="catalog-empty">📭 Нет моделей. Добавьте первую.</div>`;
                return;
            }
            let html = '';
            items.forEach((item, index) => {
                html += `
                    <div class="catalog-item">
                        <span class="cat-name">${item}</span>
                        <div class="cat-actions">
                            <button class="btn btn-warning btn-xs" onclick="editCatalogItem('${type}', ${index})">✏️</button>
                            <button class="btn btn-danger btn-xs" onclick="deleteCatalogItem('${type}', ${index})">🗑️</button>
                        </div>
                    </div>
                `;
            });
            container.innerHTML = html;
        }

        function addCatalogItem(type) {
            const inputId = {
                pc: 'newPcModel',
                monitor: 'newMonitorModel',
                mfu: 'newMfuModel',
                mic: 'newMicModel'
            } [type];
            const input = document.getElementById(inputId);
            const value = input.value.trim();
            if (!value) { alert('Введите название модели'); return; }

            if (!catalog[type]) catalog[type] = [];
            if (catalog[type].includes(value)) {
                alert('Такая модель уже есть в справочнике');
                return;
            }

            catalog[type].push(value);
            saveData();
            renderCatalogList(type, {
                pc: 'catalogListPc',
                monitor: 'catalogListMonitor',
                mfu: 'catalogListMfu',
                mic: 'catalogListMic'
            } [type]);
            input.value = '';
            updateDatalists();
        }

        function editCatalogItem(type, index) {
            const newValue = prompt('Введите новое название модели:', catalog[type][index]);
            if (newValue === null) return;
            const trimmed = newValue.trim();
            if (!trimmed) { alert('Название не может быть пустым'); return; }

            const oldValue = catalog[type][index];
            if (trimmed !== oldValue && catalog[type].includes(trimmed)) {
                alert('Такая модель уже есть в справочнике');
                return;
            }

            catalog[type][index] = trimmed;
            saveData();
            renderCatalogList(type, {
                pc: 'catalogListPc',
                monitor: 'catalogListMonitor',
                mfu: 'catalogListMfu',
                mic: 'catalogListMic'
            } [type]);
            updateDatalists();
        }

        function deleteCatalogItem(type, index) {
            if (!confirm(`Удалить модель "${catalog[type][index]}"?`)) return;
            catalog[type].splice(index, 1);
            saveData();
            renderCatalogList(type, {
                pc: 'catalogListPc',
                monitor: 'catalogListMonitor',
                mfu: 'catalogListMfu',
                mic: 'catalogListMic'
            } [type]);
            updateDatalists();
        }

        function updateCatalogLists() {
            renderCatalogList('pc', 'catalogListPc');
            renderCatalogList('monitor', 'catalogListMonitor');
            renderCatalogList('mfu', 'catalogListMfu');
            renderCatalogList('mic', 'catalogListMic');
        }

        function updateDatalists() {
            const listIds = {
                pc: 'pcModelList',
                monitor: 'monitorModelList',
                mfu: 'mfuModelList',
                mic: 'micModelList'
            };
            for (const [type, id] of Object.entries(listIds)) {
                const datalist = document.getElementById(id);
                datalist.innerHTML = '';
                (catalog[type] || []).forEach(item => {
                    const opt = document.createElement('option');
                    opt.value = item;
                    datalist.appendChild(opt);
                });
            }
        }

        // ============================================================
        // 5. ВСПОМОГАТЕЛЬНЫЕ ФУНКЦИИ
        // ============================================================

        function populateOfficeSelects() {
            const sel = document.getElementById('f_office');
            sel.innerHTML = '<option value="">-- Выберите офис --</option>';
            OFFICES.forEach(o => {
                const opt = document.createElement('option');
                opt.value = o.name;
                opt.textContent = o.name;
                sel.appendChild(opt);
            });
        }

        function populateFilterOffice() {
            const sel = document.getElementById('filterOffice');
            sel.innerHTML = '<option value="">Все офисы</option>';
            OFFICES.forEach(o => {
                const opt = document.createElement('option');
                opt.value = o.name;
                opt.textContent = o.name;
                sel.appendChild(opt);
            });
        }

        function syncMnemonic() {
            const name = document.getElementById('f_office').value;
            const found = OFFICES.find(o => o.name === name);
            document.getElementById('f_mnemonic').value = found ? found.mnemonic : '';
        }

        function setupColorPicker() {
            const container = document.getElementById('colorPicker');
            container.querySelectorAll('.cp-btn').forEach(el => {
                el.addEventListener('click', function() {
                    container.querySelectorAll('.cp-btn').forEach(b => b.classList.remove('active'));
                    this.classList.add('active');
                    document.getElementById('f_color').value = this.dataset.color;
                });
            });
        }

        // ============================================================
        // 6. ОТОБРАЖЕНИЕ ОФИСОВ
        // ============================================================

        function renderOffices() {
            const container = document.getElementById('officeList');
            const filterText = document.getElementById('filterInput').value.toLowerCase().trim();
            const filterOffice = document.getElementById('filterOffice').value;

            let filtered = records.filter(r => {
                const matchText = r.office.toLowerCase().includes(filterText) ||
                    r.mnemonic.toLowerCase().includes(filterText);
                const matchOffice = filterOffice === '' || r.office === filterOffice;
                return matchText && matchOffice;
            });

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-icon">🏢</div>
                        <h4>Нет офисов</h4>
                        <p>Добавьте офис, нажав кнопку «Добавить офис»</p>
                    </div>
                `;
                return;
            }

            let html = '';
            filtered.forEach(r => {
                const color = r.color || '#2563eb';
                html += `
                    <div class="office-card" style="border-left-color:${color}" onclick="openDetail('${r.id}')">
                        <div class="office-info">
                            <div class="color-dot" style="background:${color}"></div>
                            <span class="office-name">${r.office}</span>
                            <span class="mnemonic-badge">${r.mnemonic}</span>
                        </div>
                        <div class="office-actions">
                            <button class="btn btn-warning btn-xs" onclick="event.stopPropagation();openEditOfficeModal('${r.id}')">✏️</button>
                            <button class="btn btn-danger btn-xs" onclick="event.stopPropagation();deleteOffice('${r.id}')">🗑️</button>
                        </div>
                    </div>
                `;
            });
            container.innerHTML = html;
        }

        // ============================================================
        // 7. ОТОБРАЖЕНИЕ ИНСТРУКЦИЙ
        // ============================================================

        function renderInstructions() {
            const container = document.getElementById('instructionsList');

            if (instructions.length === 0) {
                container.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-icon">📋</div>
                        <h4>Нет инструкций</h4>
                        <p>Добавьте инструкцию, нажав кнопку «Добавить инструкцию»</p>
                    </div>
                `;
                return;
            }

            let html = '';
            instructions.forEach(instr => {
                const isFile = instr.type === 'file';
                const icon = isFile ? '📄' : '✏️';
                const typeLabel = isFile ? 'Файл' : 'Текст';
                const hasImage = instr.content && instr.content.includes('<img');
                const previewText = isFile ? instr.title : (instr.content || '').replace(/<[^>]*>/g, '').substring(0, 60);

                html += `
                    <div class="instr-item" onclick="openInstrDetail('${instr.id}')">
                        <div class="instr-info">
                            <div class="instr-title">${icon} ${instr.title || 'Без названия'} ${hasImage ? '🖼️' : ''}</div>
                            <div class="instr-meta">
                                <span class="type-badge">${typeLabel}</span>
                                <span>📅 ${instr.date || ''}</span>
                            </div>
                        </div>
                        <div class="instr-preview">${previewText}</div>
                        <div class="instr-actions" onclick="event.stopPropagation();">
                            <button class="btn btn-danger btn-xs" onclick="deleteInstruction('${instr.id}')">🗑️</button>
                        </div>
                    </div>
                `;
            });
            container.innerHTML = html;
        }

        // ============================================================
        // 8. ИНСТРУКЦИИ: ДОБАВЛЕНИЕ / РЕДАКТИРОВАНИЕ
        // ============================================================

        function openAddInstructionModal() {
            document.getElementById('instrModalTitle').textContent = '📋 Добавление инструкции';
            document.getElementById('instrSubmitBtn').textContent = '💾 Сохранить';
            document.getElementById('f_instr_edit_id').value = '';
            document.getElementById('f_instr_title').value = '';
            document.getElementById('f_instr_text').value = '';
            document.getElementById('f_instr_file').value = '';
            document.getElementById('instrFileList').innerHTML = '';
            instrFileData = null;
            document.getElementById('instrFileInput').value = '';
            openModal('instructionModal');
        }

        function openEditInstructionModal(id) {
            const instr = instructions.find(i => i.id == id);
            if (!instr) return;

            document.getElementById('instrModalTitle').textContent = '✏️ Редактирование инструкции';
            document.getElementById('instrSubmitBtn').textContent = '💾 Обновить';
            document.getElementById('f_instr_edit_id').value = id;
            document.getElementById('f_instr_title').value = instr.title || '';
            document.getElementById('f_instr_text').value = instr.type === 'text' ? instr.content : '';

            if (instr.type === 'file') {
                document.getElementById('instrFileList').innerHTML =
                    `<span class="file-tag">📎 ${instr.title} <span class="remove-file" onclick="removeInstrFile()">✕</span></span>`;
                instrFileData = instr.content;
                document.getElementById('f_instr_file').value = instr.content;
            } else {
                document.getElementById('instrFileList').innerHTML = '';
                instrFileData = null;
                document.getElementById('f_instr_file').value = '';
            }
            document.getElementById('instrFileInput').value = '';
            openModal('instructionModal');
        }

        function handleInstrFile(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                instrFileData = e.target.result;
                document.getElementById('f_instr_file').value = e.target.result;
                document.getElementById('instrFileList').innerHTML =
                    `<span class="file-tag">📎 ${file.name} <span class="remove-file" onclick="removeInstrFile()">✕</span></span>`;
            };
            reader.readAsDataURL(file);
        }

        function removeInstrFile() {
            instrFileData = null;
            document.getElementById('f_instr_file').value = '';
            document.getElementById('instrFileList').innerHTML = '';
            document.getElementById('instrFileInput').value = '';
        }

        function saveInstruction(e) {
            e.preventDefault();
            const title = document.getElementById('f_instr_title').value.trim();
            const text = document.getElementById('f_instr_text').value.trim();
            const fileData = document.getElementById('f_instr_file').value;
            const editId = document.getElementById('f_instr_edit_id').value;

            if (!title) { alert('Введите название инструкции'); return; }

            const now = new Date().toLocaleDateString() + ' ' + new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });

            let data;
            if (fileData) {
                data = {
                    type: 'file',
                    title: title,
                    content: fileData,
                    date: now
                };
            } else if (text) {
                data = {
                    type: 'text',
                    title: title,
                    content: text,
                    date: now
                };
            } else {
                alert('Введите текст или прикрепите файл');
                return;
            }

            if (editId) {
                const idx = instructions.findIndex(i => i.id == editId);
                if (idx !== -1) {
                    instructions[idx] = { ...instructions[idx], ...data };
                }
            } else {
                data.id = Date.now() + Math.random() * 1000;
                instructions.push(data);
            }

            saveData();
            renderInstructions();
            closeModal('instructionModal');
        }

        // ============================================================
        // 9. ИНСТРУКЦИИ: ДЕТАЛИ
        // ============================================================

        function openInstrDetail(id) {
            selectedInstrId = id;
            const instr = instructions.find(i => i.id == id);
            if (!instr) return;

            document.getElementById('instrDetailTitle').textContent = `📋 ${instr.title || 'Инструкция'}`;

            const body = document.getElementById('instrDetailBody');

            if (instr.type === 'file') {
                // Для файлов показываем информацию и кнопку скачивания
                body.innerHTML = `
                    <div class="file-display">
                        <div style="font-size:48px;margin-bottom:12px;">📄</div>
                        <div style="font-size:16px;font-weight:600;margin-bottom:4px;">${instr.title || 'Файл'}</div>
                        <div style="font-size:13px;color:#94a3b8;margin-bottom:12px;">
                            📅 ${instr.date || ''} &nbsp;|&nbsp; <span class="type-badge" style="background:#dbeafe;color:#2563eb;padding:0 10px;border-radius:30px;font-size:11px;font-weight:600;text-transform:uppercase;">Файл</span>
                        </div>
                        <div style="font-size:14px;color:#475569;margin-bottom:16px;">
                            ⚡ Этот файл не может быть отображён в браузере напрямую.<br />
                            Нажмите кнопку ниже, чтобы скачать его.
                        </div>
                        <button class="btn btn-download" onclick="downloadInstrFile('${instr.id}')" style="padding:10px 28px;font-size:15px;">
                            ⬇️ Скачать ${instr.title || 'файл'}
                        </button>
                    </div>
                    <div class="instr-meta-bottom" style="margin-top:12px;padding-top:8px;border-top:1px solid #f1f5f9;font-size:12px;color:#94a3b8;">
                        <strong>Дата добавления:</strong> ${instr.date || ''} &nbsp;|&nbsp; <strong>Тип:</strong> Файл
                    </div>
                `;
            } else {
                // Текстовая инструкция
                let content = instr.content || 'Текст отсутствует';
                const isHTML = content.includes('<img') || content.includes('<div') || content.includes('<p') || content.includes('<h');
                if (isHTML) {
                    body.innerHTML = `
                        <div class="instr-text" style="white-space:pre-wrap;word-break:break-word;">${content}</div>
                        <div class="instr-meta-bottom" style="margin-top:12px;padding-top:8px;border-top:1px solid #f1f5f9;font-size:12px;color:#94a3b8;">
                            <strong>Дата добавления:</strong> ${instr.date || ''} &nbsp;|&nbsp; <strong>Тип:</strong> Текст ${content.includes('<img') ? '🖼️ (с картинками)' : ''}
                        </div>
                    `;
                } else {
                    body.innerHTML = `
                        <div class="instr-text" style="white-space:pre-wrap;word-break:break-word;background:#f8fafc;padding:16px;border-radius:12px;border:1px solid #eef2f6;">${content}</div>
                        <div class="instr-meta-bottom" style="margin-top:12px;padding-top:8px;border-top:1px solid #f1f5f9;font-size:12px;color:#94a3b8;">
                            <strong>Дата добавления:</strong> ${instr.date || ''} &nbsp;|&nbsp; <strong>Тип:</strong> Текст
                        </div>
                    `;
                }
            }

            document.getElementById('instrDetailEditBtn').onclick = function() {
                closeModal('instrDetailModal');
                setTimeout(() => openEditInstructionModal(id), 200);
            };
            openModal('instrDetailModal');
        }

        // ============================================================
        // 10. СКАЧИВАНИЕ ФАЙЛА ИНСТРУКЦИИ
        // ============================================================

        function downloadInstrFile(id) {
            const instr = instructions.find(i => i.id == id);
            if (!instr) return;

            const content = instr.content || '';
            let filename = instr.title || 'инструкция';

            // Определяем расширение по типу контента
            let ext = 'bin';
            if (content.startsWith('data:image/')) {
                const match = content.match(/data:image\/(\w+)/);
                ext = match ? match[1] : 'png';
            } else if (content.startsWith('data:application/pdf')) {
                ext = 'pdf';
            } else if (content.includes('vnd.openxmlformats-officedocument.spreadsheetml')) {
                ext = 'xlsx';
            } else if (content.includes('vnd.openxmlformats-officedocument.wordprocessingml')) {
                ext = 'docx';
            } else if (content.includes('vnd.openxmlformats-officedocument.presentationml')) {
                ext = 'pptx';
            } else if (content.includes('<html') || content.includes('<body')) {
                ext = 'html';
            } else if (content.startsWith('data:text/plain')) {
                ext = 'txt';
            } else if (content.startsWith('data:text/csv')) {
                ext = 'csv';
            } else if (content.startsWith('data:application/json')) {
                ext = 'json';
            } else if (content.startsWith('data:video/')) {
                const match = content.match(/data:video\/(\w+)/);
                ext = match ? match[1] : 'mp4';
            } else if (content.startsWith('data:audio/')) {
                const match = content.match(/data:audio\/(\w+)/);
                ext = match ? match[1] : 'mp3';
            }

            // Добавляем расширение, если его нет
            if (!filename.includes('.')) {
                filename = `${filename}.${ext}`;
            }

            // Скачиваем файл
            if (content.startsWith('data:')) {
                const link = document.createElement('a');
                link.href = content;
                link.download = filename;
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
            } else {
                // Если это не data URL — создаём Blob
                const blob = new Blob([content], { type: 'application/octet-stream' });
                const url = URL.createObjectURL(blob);
                const link = document.createElement('a');
                link.href = url;
                link.download = filename;
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
                setTimeout(() => URL.revokeObjectURL(url), 1000);
            }
        }

        function editInstrFromDetail() {
            if (selectedInstrId) {
                closeModal('instrDetailModal');
                setTimeout(() => openEditInstructionModal(selectedInstrId), 200);
            }
        }

        function deleteInstrFromDetail() {
            if (selectedInstrId && confirm('Удалить эту инструкцию?')) {
                deleteInstruction(selectedInstrId);
                closeModal('instrDetailModal');
            }
        }

        function deleteInstruction(id) {
            if (!confirm('Удалить инструкцию?')) return;
            instructions = instructions.filter(i => i.id != id);
            saveData();
            renderInstructions();
            if (selectedInstrId == id) closeModal('instrDetailModal');
        }

        function clearAllInstructions() {
            if (instructions.length === 0) {
                alert('📭 Инструкций нет');
                return;
            }
            if (confirm(`🗑️ Удалить все ${instructions.length} инструкций?`)) {
                instructions = [];
                saveData();
                renderInstructions();
                updateBadges();
                if (selectedInstrId) {
                    closeModal('instrDetailModal');
                }
            }
        }

        // ============================================================
        // 11. ОФИСЫ: ДОБАВЛЕНИЕ / РЕДАКТИРОВАНИЕ
        // ============================================================

        function openAddOfficeModal() {
            document.getElementById('officeModalTitle').textContent = '➕ Добавление офиса';
            document.getElementById('officeSubmitBtn').textContent = '💾 Сохранить';
            document.getElementById('f_edit_id').value = '';
            document.getElementById('officeForm').reset();
            document.getElementById('f_mnemonic').value = '';
            document.getElementById('f_color').value = '#2563eb';
            document.querySelectorAll('.cp-btn').forEach((b, i) => b.classList.toggle('active', i === 0));

            document.getElementById('f_pc_model').value = DEFAULTS.pc_model;
            document.getElementById('f_pc_ram').value = DEFAULTS.pc_ram;
            document.getElementById('f_pc_cpu').value = DEFAULTS.pc_cpu;
            document.getElementById('f_mon_model').value = DEFAULTS.mon_model;
            document.getElementById('f_mic_model').value = DEFAULTS.mic_model;
            document.getElementById('f_ip').value = DEFAULTS.ip;
            document.getElementById('f_mask').value = DEFAULTS.mask;
            document.getElementById('f_gateway').value = DEFAULTS.gateway;
            document.getElementById('f_cord').value = 'Нет';

            updateDatalists();
            openModal('officeModal');
        }

        function openEditOfficeModal(id) {
            const r = records.find(rec => rec.id == id);
            if (!r) return;

            document.getElementById('officeModalTitle').textContent = '✏️ Редактирование офиса';
            document.getElementById('officeSubmitBtn').textContent = '💾 Обновить';
            document.getElementById('f_edit_id').value = id;

            document.getElementById('f_office').value = r.office || '';
            syncMnemonic();
            document.getElementById('f_pc_model').value = r.pc_model || '';
            document.getElementById('f_pc_sn').value = r.pc_sn || '';
            document.getElementById('f_pc_ram').value = r.pc_ram || '';
            document.getElementById('f_pc_cpu').value = r.pc_cpu || '';
            document.getElementById('f_mon_model').value = r.mon_model || '';
            document.getElementById('f_mon_sn').value = r.mon_sn || '';
            document.getElementById('f_mfu_model').value = r.mfu_model || '';
            document.getElementById('f_mfu_sn').value = r.mfu_sn || '';
            document.getElementById('f_mic_model').value = r.mic_model || '';
            document.getElementById('f_mic_sn').value = r.mic_sn || '';
            document.getElementById('f_ip').value = r.ip || '';
            document.getElementById('f_mask').value = r.mask || '';
            document.getElementById('f_gateway').value = r.gateway || '';
            document.getElementById('f_cord').value = r.cord || 'Нет';
            document.getElementById('f_color').value = r.color || '#2563eb';

            document.querySelectorAll('.cp-btn').forEach(b => {
                b.classList.toggle('active', b.dataset.color === (r.color || '#2563eb'));
            });

            updateDatalists();
            openModal('officeModal');
        }

        function saveOffice(e) {
            e.preventDefault();
            const office = document.getElementById('f_office').value;
            if (!office) { alert('Выберите офис!'); return; }

            const editId = document.getElementById('f_edit_id').value;
            const data = {
                office,
                mnemonic: document.getElementById('f_mnemonic').value,
                pc_model: document.getElementById('f_pc_model').value.trim() || DEFAULTS.pc_model,
                pc_sn: document.getElementById('f_pc_sn').value.trim(),
                pc_ram: document.getElementById('f_pc_ram').value.trim() || DEFAULTS.pc_ram,
                pc_cpu: document.getElementById('f_pc_cpu').value.trim() || DEFAULTS.pc_cpu,
                mon_model: document.getElementById('f_mon_model').value.trim() || DEFAULTS.mon_model,
                mon_sn: document.getElementById('f_mon_sn').value.trim(),
                mfu_model: document.getElementById('f_mfu_model').value.trim(),
                mfu_sn: document.getElementById('f_mfu_sn').value.trim(),
                mic_model: document.getElementById('f_mic_model').value.trim() || DEFAULTS.mic_model,
                mic_sn: document.getElementById('f_mic_sn').value.trim(),
                ip: document.getElementById('f_ip').value.trim(),
                mask: document.getElementById('f_mask').value.trim(),
                gateway: document.getElementById('f_gateway').value.trim(),
                cord: document.getElementById('f_cord').value,
                color: document.getElementById('f_color').value || '#2563eb'
            };

            if (editId) {
                const idx = records.findIndex(r => r.id == editId);
                if (idx !== -1) records[idx] = { ...records[idx], ...data };
            } else {
                data.id = Date.now() + Math.random() * 1000;
                records.push(data);
            }

            saveData();
            renderOffices();
            closeModal('officeModal');
        }

        function deleteOffice(id) {
            if (!confirm('Удалить офис?')) return;
            records = records.filter(r => r.id != id);
            saveData();
            renderOffices();
            if (selectedId == id) closeModal('detailModal');
        }

        // ============================================================
        // 12. ДЕТАЛИ ОФИСА
        // ============================================================

        function openDetail(id) {
            selectedId = id;
            const r = records.find(rec => rec.id == id);
            if (!r) return;

            document.getElementById('detailColor').style.background = r.color || '#2563eb';
            document.getElementById('detailOfficeName').textContent = r.office;
            document.getElementById('detailMnemonicLabel').textContent = r.mnemonic;

            const body = document.getElementById('detailEquipBody');
            let html = '';

            // ПК
            const pcHasData = r.pc_model || r.pc_sn || r.pc_ram || r.pc_cpu;
            html += `<div class="detail-equip-group">`;
            html += `<div class="equip-head">💻 ПК ${pcHasData ? '' : '<span class="empty-mark">—</span>'}</div>`;
            if (pcHasData) {
                html += `<div class="equip-body">`;
                if (r.pc_model) html += `${r.pc_model}<br />`;
                if (r.pc_sn) html += `SN: ${r.pc_sn}<br />`;
                const specs = [];
                if (r.pc_cpu) specs.push(r.pc_cpu);
                if (r.pc_ram) specs.push(`${r.pc_ram}ГБ`);
                if (specs.length) html += `<span class="specs">${specs.join(' | ')}</span>`;
                html += `</div>`;
            }
            html += `</div>`;

            // Монитор
            const monHasData = r.mon_model || r.mon_sn;
            html += `<hr class="detail-equip-divider" />`;
            html += `<div class="detail-equip-group">`;
            html += `<div class="equip-head">🖥️ Монитор ${monHasData ? '' : '<span class="empty-mark">—</span>'}</div>`;
            if (monHasData) {
                html += `<div class="equip-body">`;
                if (r.mon_model) html += `${r.mon_model}<br />`;
                if (r.mon_sn) html += `SN: ${r.mon_sn}`;
                html += `</div>`;
            }
            html += `</div>`;

            // МФУ
            const mfuHasData = r.mfu_model || r.mfu_sn;
            html += `<hr class="detail-equip-divider" />`;
            html += `<div class="detail-equip-group">`;
            html += `<div class="equip-head">🖨️ МФУ ${mfuHasData ? '' : '<span class="empty-mark">—</span>'}</div>`;
            if (mfuHasData) {
                html += `<div class="equip-body">`;
                if (r.mfu_model) html += `${r.mfu_model}<br />`;
                if (r.mfu_sn) html += `SN: ${r.mfu_sn}`;
                html += `</div>`;
            }
            html += `</div>`;

            // Микрофон
            const micHasData = r.mic_model || r.mic_sn;
            html += `<hr class="detail-equip-divider" />`;
            html += `<div class="detail-equip-group">`;
            html += `<div class="equip-head">🎤 Микрофон ${micHasData ? '' : '<span class="empty-mark">—</span>'}</div>`;
            if (micHasData) {
                html += `<div class="equip-body">`;
                if (r.mic_model) html += `${r.mic_model}<br />`;
                if (r.mic_sn) html += `SN: ${r.mic_sn}`;
                html += `</div>`;
            }
            html += `</div>`;

            // Сетевые настройки
            const hasNetwork = r.ip || r.mask || r.gateway;
            if (hasNetwork) {
                html += `<hr class="detail-equip-divider" />`;
                html += `<div class="detail-network">`;
                html += `<div class="equip-head">🌐 Сетевые настройки</div>`;
                html += `<div class="equip-body">`;
                if (r.ip) html += `<div>IP-адрес: <strong>${r.ip}</strong></div>`;
                if (r.mask) html += `<div>Маска: <strong>${r.mask}</strong></div>`;
                if (r.gateway) html += `<div>Шлюз: <strong>${r.gateway}</strong></div>`;
                html += `</div>`;
                html += `</div>`;
            }

            body.innerHTML = html;

            // Аккорд
            const cordValue = r.cord || 'Нет';
            const cordHtml = document.createElement('div');
            cordHtml.className = 'detail-cord-row';
            cordHtml.innerHTML = `🔌 Аккорд: <span class="${cordValue === 'Есть' ? 'cord-yes' : 'cord-no'}">${cordValue}</span>`;
            body.appendChild(cordHtml);

            // Дата/время
            const now = new Date();
            const timestamp = now.toLocaleDateString() + ', ' + now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });
            document.getElementById('detailTimestamp').textContent = timestamp;

            document.getElementById('detailEditBtn').onclick = function() {
                closeModal('detailModal');
                setTimeout(() => openEditOfficeModal(id), 200);
            };

            openModal('detailModal');
        }

        function editFromDetail() {
            if (selectedId) {
                closeModal('detailModal');
                setTimeout(() => openEditOfficeModal(selectedId), 200);
            }
        }

        function deleteFromDetail() {
            if (selectedId && confirm('Удалить этот офис?')) {
                deleteOffice(selectedId);
                closeModal('detailModal');
            }
        }

        // ============================================================
        // 13. ОБЩИЕ ФУНКЦИИ ДЛЯ МОДАЛОК
        // ============================================================

        function openModal(id) {
            document.getElementById(id).classList.add('open');
        }

        function closeModal(id) {
            document.getElementById(id).classList.remove('open');
            if (id === 'detailModal') selectedId = null;
            if (id === 'instrDetailModal') selectedInstrId = null;
        }

        document.querySelectorAll('.modal-overlay').forEach(el => {
            el.addEventListener('click', function(e) {
                if (e.target === this) {
                    this.classList.remove('open');
                    if (this.id === 'detailModal') selectedId = null;
                    if (this.id === 'instrDetailModal') selectedInstrId = null;
                }
            });
        });

        // ============================================================
        // 14. ФИЛЬТРЫ
        // ============================================================

        function resetFilters() {
            document.getElementById('filterInput').value = '';
            document.getElementById('filterOffice').value = '';
            renderOffices();
        }

        // ============================================================
        // 15. ЭКСПОРТ
        // ============================================================

        function toggleExportMenu() {
            document.getElementById('exportMenu').classList.toggle('open');
        }

        document.addEventListener('click', function(e) {
            if (!e.target.closest('.export-dropdown')) {
                document.getElementById('exportMenu').classList.remove('open');
            }
        });

        function exportData(format) {
            document.getElementById('exportMenu').classList.remove('open');
            const now = new Date().toISOString().slice(0, 10);

            switch (format) {
                case 'json':
                    const data = { offices: records, instructions: instructions, catalog: catalog };
                    downloadFile(JSON.stringify(data, null, 2), `finam_data_${now}.json`, 'application/json');
                    break;

                case 'csv':
                    let csv = 'Офис,Мнемоника,ПК_модель,ПК_SN,ПК_ОЗУ,ПК_процессор,Монитор_модель,Монитор_SN,МФУ_модель,МФУ_SN,Микрофон_модель,Микрофон_SN,IP-адрес,Маска,Шлюз,Аккорд,Цвет\n';
                    records.forEach(r => {
                        csv +=
                            `"${r.office}","${r.mnemonic}","${r.pc_model || ''}","${r.pc_sn || ''}","${r.pc_ram || ''}","${r.pc_cpu || ''}","${r.mon_model || ''}","${r.mon_sn || ''}","${r.mfu_model || ''}","${r.mfu_sn || ''}","${r.mic_model || ''}","${r.mic_sn || ''}","${r.ip || ''}","${r.mask || ''}","${r.gateway || ''}","${r.cord || 'Нет'}","${r.color || ''}"\n`;
                    });
                    downloadFile(csv, `finam_offices_${now}.csv`, 'text/csv;charset=utf-8');
                    break;

                case 'csv-instr':
                    let csvInstr = 'Название,Тип,Содержимое,Дата\n';
                    instructions.forEach(i => {
                        const content = i.type === 'file' ? `[ФАЙЛ] ${i.title}` : i.content.replace(/,/g, ';').replace(
                            /\n/g, ' ').replace(/<[^>]*>/g, '');
                        csvInstr += `"${i.title}","${i.type}","${content}","${i.date || ''}"\n`;
                    });
                    downloadFile(csvInstr, `finam_instructions_${now}.csv`, 'text/csv;charset=utf-8');
                    break;

                case 'html':
                    let html = `<html><head><meta charset="utf-8"><title>Отчёт Банк ФИНАМ</title>
                        <style>body{font-family:sans-serif;padding:20px;background:#f5f7fa;}
                        h1{color:#1e293b;}table{width:100%;border-collapse:collapse;margin:10px 0;}
                        th{background:#2563eb;color:#fff;padding:8px;text-align:left;}
                        td{border-bottom:1px solid #e2e8f0;padding:8px;}
                        .section{margin:30px 0;}
                        img{max-width:200px;max-height:100px;border-radius:4px;}</style></head><body>
                        <h1>🏦 Банк ФИНАМ - Отчёт</h1>
                        <p>Дата: ${new Date().toLocaleString()}</p>
                        <div class="section"><h2>Офисы (${records.length})</h2>
                        <table><tr><th>Офис</th><th>Мнемоника</th><th>ПК</th><th>Монитор</th><th>МФУ</th><th>Микрофон</th><th>IP</th><th>Маска</th><th>Шлюз</th><th>Аккорд</th></tr>`;
                    records.forEach(r => {
                        html +=
                            `<tr><td>${r.office}</td><td>${r.mnemonic}</td><td>${r.pc_model || '-'}</td><td>${r.mon_model || '-'}</td><td>${r.mfu_model || '-'}</td><td>${r.mic_model || '-'}</td><td>${r.ip || '-'}</td><td>${r.mask || '-'}</td><td>${r.gateway || '-'}</td><td>${r.cord || 'Нет'}</td></tr>`;
                    });
                    html += `</table></div>
                        <div class="section"><h2>Инструкции (${instructions.length})</h2>
                        <table><tr><th>Название</th><th>Тип</th><th>Содержимое</th><th>Дата</th></tr>`;
                    instructions.forEach(i => {
                        const content = i.type === 'file' ? `📎 ${i.title}` : (i.content || '').replace(/<[^>]*>/g,
                            '').substring(0, 100);
                        html +=
                            `<tr><td>${i.title}</td><td>${i.type}</td><td>${content}</td><td>${i.date || ''}</td></tr>`;
                    });
                    html += `</table></div>
                        <div class="section"><h2>Справочники</h2>
                        <table><tr><th>Тип</th><th>Модели</th></tr>
                        <tr><td>ПК</td><td>${(catalog.pc || []).join(', ')}</td></tr>
                        <tr><td>Мониторы</td><td>${(catalog.monitor || []).join(', ')}</td></tr>
                        <tr><td>МФУ</td><td>${(catalog.mfu || []).join(', ')}</td></tr>
                        <tr><td>Микрофоны</td><td>${(catalog.mic || []).join(', ')}</td></tr>
                        </table></div>
                        </body></html>`;
                    downloadFile(html, `finam_report_${now}.html`, 'text/html;charset=utf-8');
                    break;

                case 'txt':
                    let txt = '🏦 БАНК ФИНАМ - ОТЧЁТ\n';
                    txt += `Дата: ${new Date().toLocaleString()}\n`;
                    txt += `${'='.repeat(60)}\n\n`;
                    txt += `ОФИСЫ (${records.length}):\n`;
                    records.forEach(r => {
                        txt += `\n${r.office} (${r.mnemonic})\n`;
                        txt += `  ПК: ${r.pc_model || '-'} (SN: ${r.pc_sn || '-'}, ${r.pc_ram || '-'}ГБ, ${r.pc_cpu || '-'})\n`;
                        txt += `  Монитор: ${r.mon_model || '-'} (SN: ${r.mon_sn || '-'})\n`;
                        txt += `  МФУ: ${r.mfu_model || '-'} (SN: ${r.mfu_sn || '-'})\n`;
                        txt += `  Микрофон: ${r.mic_model || '-'} (SN: ${r.mic_sn || '-'})\n`;
                        txt += `  IP: ${r.ip || '-'} / Маска: ${r.mask || '-'} / Шлюз: ${r.gateway || '-'}\n`;
                        txt += `  Аккорд: ${r.cord || 'Нет'}\n`;
                    });
                    txt += `\n${'='.repeat(60)}\n\n`;
                    txt += `ИНСТРУКЦИИ (${instructions.length}):\n`;
                    instructions.forEach(i => {
                        const content = i.type === 'file' ? `[ФАЙЛ] ${i.title}` : i.content.replace(/<[^>]*>/g,
                            '').substring(0, 200);
                        txt += `\n${i.title} [${i.type}] ${i.date || ''}\n  ${content}...\n`;
                    });
                    txt += `\n${'='.repeat(60)}\n\n`;
                    txt += `СПРАВОЧНИКИ:\n`;
                    txt += `  ПК: ${(catalog.pc || []).join(', ')}\n`;
                    txt += `  Мониторы: ${(catalog.monitor || []).join(', ')}\n`;
                    txt += `  МФУ: ${(catalog.mfu || []).join(', ')}\n`;
                    txt += `  Микрофоны: ${(catalog.mic || []).join(', ')}\n`;
                    downloadFile(txt, `finam_report_${now}.txt`, 'text/plain;charset=utf-8');
                    break;

                default:
                    alert('Неизвестный формат');
            }
        }

        function downloadFile(content, filename, mimeType) {
            const blob = new Blob([content], { type: mimeType });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            setTimeout(() => URL.revokeObjectURL(url), 1000);
        }

        // ============================================================
        // 16. ИМПОРТ
        // ============================================================

        function importData(e) {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(ev) {
                try {
                    const data = JSON.parse(ev.target.result);
                    if (data.offices && Array.isArray(data.offices)) {
                        if (confirm(
                                `Импортировать ${data.offices.length} офисов, ${data.instructions ? data.instructions.length : 0} инструкций и справочники?`
                                )) {
                            records = data.offices;
                            instructions = data.instructions || [];
                            if (data.catalog) {
                                for (const key of ['pc', 'monitor', 'mfu', 'mic']) {
                                    if (data.catalog[key]) catalog[key] = data.catalog[key];
                                }
                            }
                            saveData();
                            renderOffices();
                            renderInstructions();
                            updateCatalogLists();
                            updateDatalists();
                            alert('Импорт выполнен успешно!');
                        }
                    } else {
                        alert('Неверный формат файла');
                    }
                } catch {
                    alert('Ошибка чтения файла');
                }
            };
            reader.readAsText(file);
            e.target.value = '';
        }

        // ============================================================
        // 17. ЗАПУСК
        // ============================================================

        document.addEventListener('DOMContentLoaded', init);
    </script>
</body>
</html>
