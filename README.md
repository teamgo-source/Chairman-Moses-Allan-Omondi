<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Moses Allan Omondi - Interactive Profile</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #084008 0%, #d4ff85 100%);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
        }
        
        .header {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
            margin-bottom: 30px;
            text-align: center;
        }
        
        .header h1 {
            color: #2d3748;
            font-size: 2em;
            margin-bottom: 10px;
        }
        
        .header p {
            color: #4a5568;
            font-size: 1.1em;
        }
        
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .card {
            background: white;
            border-radius: 12px;
            padding: 25px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.15);
            cursor: pointer;
            transition: all 0.3s ease;
            border-left: 5px solid #084008;
        }
        
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.25);
        }
        
        .card h2 {
            color: #084008;
            font-size: 1.3em;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
        }
        
        .card h2::before {
            content: '→';
            margin-right: 10px;
            font-weight: bold;
        }
        
        .content-section {
            background: white;
            border-radius: 12px;
            padding: 35px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.15);
            display: none;
            margin-bottom: 20px;
        }
        
        .content-section.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .content-section h2 {
            color: #2d3748;
            font-size: 1.8em;
            margin-bottom: 20px;
            border-bottom: 3px solid #084008;
            padding-bottom: 10px;
        }
        
        .content-section h3 {
            color: #4a5568;
            font-size: 1.3em;
            margin-top: 25px;
            margin-bottom: 15px;
        }
        
        .content-section ul {
            list-style: none;
            padding-left: 0;
        }
        
        .content-section li {
            padding: 10px 0;
            padding-left: 25px;
            position: relative;
            color: #2d3748;
            line-height: 1.6;
        }
        
        .content-section li::before {
            content: '▸';
            position: absolute;
            left: 0;
            color: #084008;
            font-weight: bold;
        }
        
        .back-btn {
            background: #084008;
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1em;
            margin-top: 20px;
            transition: all 0.3s ease;
        }
        
        .back-btn:hover {
            background: #0a5f0a;
            transform: translateY(-2px);
        }
        
        .tag {
            display: inline-block;
            background: #e8f5e8;
            color: #084008;
            padding: 5px 12px;
            border-radius: 15px;
            font-size: 0.9em;
            margin: 5px 5px 5px 0;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>MOSES ALLAN OMONDI - MKISM, CMILT, MIoDK.</h1>
            <p>CHAIRMAN'S LEADERSHIP & GOVERNANCE PROFILE</p>
            <p><strong>27+ Years SCM Practice | Board-Level Governance | Global Consultancy | Multi-Sector Exposure</strong></p>
        </div>
        
        <div id="menu" class="grid">
            <div class="card" onclick="showSection('governance')">
                <h2>Board & Corporate Governance</h2>
                <p>Cross-sector governance experience spanning environment, professional associations, and institutional leadership</p>
            </div>
            
            <div class="card" onclick="showSection('consultancy')">
                <h2>International Consultancy</h2>
                <p>Global consulting assignments with UNCTAD, World Bank, AfDB, USDA, EU, and UN</p>
            </div>
            
            <div class="card" onclick="showSection('leadership')">
                <h2>Senior SCM Leadership</h2>
                <p>Executive supply chain positions across hospitality, ICT, academia, and logistics sectors</p>
            </div>
            
            <div class="card" onclick="showSection('education')">
                <h2>Education & Executive Learning</h2>
                <p>Advanced degrees and executive certifications from leading global institutions</p>
            </div>
            
            <div class="card" onclick="showSection('affiliations')">
                <h2>Professional Affiliations</h2>
                <p>Memberships and accreditations with premier professional bodies worldwide</p>
            </div>
        </div>
        
        <!-- Governance Section -->
        <div id="governance" class="content-section">
            <h2>BOARD & CORPORATE GOVERNANCE EXPERIENCE</h2>
            <h3>Cross-Sector & Public-Interest Governance</h3>
            <ul>
                <li>Sector Board Member – Environment, Water & Natural Resources, KEPSA</li>
                <li>Member, Program Advisory Committee (PAC) – Amnesty International (Kenya Chapter)<br>
                    <span class="tag">Committee chaired by Advocate Houghton Irungu</span></li>
                <li>Council Representative – Association of Professional Societies of East Africa (APSEA)<br>
                    <span class="tag">Chaired by FCS Prof. N. S. Letting</span></li>
                <li>Council Member – Kenya Institute of Supplies Management (KISM)</li>
                <li>Board Chairman – Kenya College of Supply Chain Management (KCSCM)</li>
                <li>Chairman – Registration & Licensing Committee (RC-Statutory)</li>
                <li>Chairman – Corporate Affairs Committee (CAC)</li>
                <li>Member - National Taskforce for Development of Sustainable Public Procurement Policy Framework - Appointed by CS National Treasury</li>
            </ul>
            <p style="margin-top: 20px; font-style: italic; color: #4a5568;">
                <strong>Governance Focus:</strong> policy oversight, professional standards, licensing, ethics, institutional reform, and leadership succession.
            </p>
            <button class="back-btn" onclick="showMenu()">← Back to Menu</button>
        </div>
        
        <!-- Consultancy Section -->
        <div id="consultancy" class="content-section">
            <h2>INTERNATIONAL CONSULTANCY & DEVELOPMENT PRACTICE</h2>
            <p style="margin-bottom: 20px; color: #4a5568; line-height: 1.6;">
                An active International Supply Chain & Value Chain Development Consultant, delivering assignments for leading global and regional institutions across Africa & Asia, including:
            </p>
            <ul>
                <li>UNCTAD / ITC (WTO) – Kenya, Ghana, Nigeria, Bangladesh</li>
                <li>World Bank Procurement Frameworks– Digital Transformation Program (DTP) Tanzania (ESAMI)</li>
                <li>African Development Bank (AfDB) – IGAD Kibiku Project - Procurement Bid Specification & Devp.</li>
                <li>USDA – Livestock and agri-value chain programs (Kenya)</li>
                <li>EU / CDE – SCM capacity building for MSMEs</li>
                <li>HortiGreen & Fundación Sustalde (Spain) – SDG 12 -Sustainable (Consumption & Production) Sourcing</li>
                <li>GIZ Technical Consultant Database</li>
                <li>UN Consultant - Index #10181859</li>
                <li>Overseas Advisory Group (OAG) – Cameroon, Belgium & Canada - Consulting Agreement</li>
                <li>Master Trainer Africa (ToT) - International Trade Centre/ WTO. (UNCTAD)</li>
            </ul>
            <p style="margin-top: 20px; font-style: italic; color: #4a5568;">
                <strong>Strategic Value:</strong> opening structured pathways for Supply Practitioners to access consulting, development, and international assignments.
            </p>
            <button class="back-btn" onclick="showMenu()">← Back to Menu</button>
        </div>
        
        <!-- Leadership Section -->
        <div id="leadership" class="content-section">
            <h2>SENIOR SUPPLY CHAIN LEADERSHIP (PRACTICE)</h2>
            <ul>
                <li>IHG Group (InterContinental Nairobi) – Head of Supply Chain Management</li>
                <li>AccessKenya Group – Group Procurement Manager</li>
                <li>Daystar University – Procurement & Contracts Head</li>
                <li>DHL Supply Chain (formerly Tibbet & Britten Africa) – Procurement Officer</li>
                <li>G4S (formerly Securicor) – Purchasing Assistant</li>
            </ul>
            <h3 style="margin-top: 30px;">Sector Coverage</h3>
            <div style="margin-top: 15px;">
                <span class="tag">Hospitality</span>
                <span class="tag">ICT</span>
                <span class="tag">Academia</span>
                <span class="tag">Warehousing, Distribution & Logistics</span>
                <span class="tag">Security</span>
            </div>
            <h3 style="margin-top: 25px;">Operational Reach</h3>
            <div style="margin-top: 15px;">
                <span class="tag">Public Sector</span>
                <span class="tag">Private Sector</span>
                <span class="tag">NGOs</span>
                <span class="tag">Development Agencies</span>
            </div>
            <button class="back-btn" onclick="showMenu()">← Back to Menu</button>
        </div>
        
        <!-- Education Section -->
        <div id="education" class="content-section">
            <h2>EDUCATION, EXECUTIVE LEARNING & PROFESSIONAL FORMATION</h2>
            <ul>
                <li>Master of Science Degree (MSc) in Procurement – University of South Wales, Cardiff, Wales UK</li>
                <li>Studied Bachelor of Commerce (Purchasing & Business Logistics) – Daystar University</li>
                <li>Executive Leadership Education (ELE) for Supply Chain Transformation - Strathmore University</li>
                <li>Monitoring & Evaluation (M&E) Certification - Amref International University (AMIU)</li>
                <li>International Diploma in Supply Chain Management – UNCTAD / ITC (Geneva)</li>
                <li>CIPS Diploma – Chartered Institute of Purchasing & Supply (UK)</li>
                <li>Project Management Certification – Harvard (USA) designed program</li>
                <li>Advanced Leadership & Development Program (ALDP) – IHG Global</li>
            </ul>
            <button class="back-btn" onclick="showMenu()">← Back to Menu</button>
        </div>
        
        <!-- Affiliations Section -->
        <div id="affiliations" class="content-section">
            <h2>PROFESSIONAL AFFILIATIONS & MEMBERSHIPS</h2>
            <ul>
                <li>Member Institute of Directors of Kenya (MIoDK) # 1952</li>
                <li>Kenya Institute of Supplies Management (KISM) – Licensed SCM Practitioner #K1453/2019</li>
                <li>Chartered Member (CMILT) Institute of Logistics & Transport (CILT – UK)</li>
                <li>International Trade Centre (ITC–UNCTAD) – MLS-SCM</li>
                <li>University of South Wales (UK) – Alumni Network</li>
                <li>Alumni UK | British Council</li>
                <li>12Manage - Global Online Leadership & Management Forum</li>
            </ul>
            <button class="back-btn" onclick="showMenu()">← Back to Menu</button>
        </div>
    </div>
    
    <script>
        function showSection(sectionId) {
            document.getElementById('menu').style.display = 'none';
            document.querySelectorAll('.content-section').forEach(section => {
                section.classList.remove('active');
            });
            document.getElementById(sectionId).classList.add('active');
        }
        
        function showMenu() {
            document.getElementById('menu').style.display = 'grid';
            document.querySelectorAll('.content-section').forEach(section => {
                section.classList.remove('active');
            });
        }
    </script>
</body>
</html>
